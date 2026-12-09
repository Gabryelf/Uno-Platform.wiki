

## Сначала мелкие правки в том, что уже есть

**1. Сессии не закрываются.** В каждом обработчике вы делаете `db = SessionLocal()` и никогда не вызываете `db.close()`. В учебном проекте это незаметно, но в реальном поток запросов выест все коннекты. Правильный паттерн FastAPI — зависимость:

```python
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# и дальше в обработчиках:
@app.post("/items/")
def create_item(name: str, description: str, db: Session = Depends(get_db)):
    ...
```

**2. `update_item` упадёт с 500, если объекта нет** — `db_item` будет `None`. То же с `delete_item`. Добавьте:

```python
    db_item = db.query(Item).filter(Item.id == item_id).first()
    if db_item is None:
        raise HTTPException(status_code=404, detail="Item not found")
```

**3. `if r.ping():` в `read_root`** — если Redis лежит, переменные `redis_status` и `visits` не определены, и Jinja упадёт с `UndefinedError`. Оберните в `try/except` или заведите ветку `else`.

**4. `@app.on_event("startup")` устарел** — в новых версиях FastAPI рекомендуют lifespan:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    init_visits()
    yield

app = FastAPI(lifespan=lifespan)
```

## Шаг 1. Модуль MongoDB в services

Ставим: `pip install pymongo`. Клонировать стиль вашего `redis_stats.py` — обёртка с функциями:

```python
# services/mongo_stats.py
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/", serverSelectionTimeoutMS=5000)
db = client["app_db"]
collections = db["collections"]   # «коллекции товаров» пользователей


def init_mongo():
    """Проверяем связь и создаём индекс при старте."""
    client.admin.command("ping")
    collections.create_index("user_id", unique=False)


def add_item_to_collection(user_id: int, name: str, description: str, price: float) -> dict:
    doc = {
        "user_id": user_id,
        "name": name,
        "description": description,
        "price": price,
    }
    result = collections.insert_one(doc)
    doc["_id"] = result.inserted_id
    return doc


def get_user_collection(user_id: int) -> list[dict]:
    # bson ObjectId не сериализуется в JSON — конвертируем в str
    items = list(collections.find({"user_id": user_id}))
    for item in items:
        item["_id"] = str(item["_id"])
    return items


def delete_collection_item(user_id: int, item_id: str) -> bool:
    from bson import ObjectId
    result = collections.delete_one({"_id": ObjectId(item_id), "user_id": user_id})
    return result.deleted_count > 0
```

Важные моменты: MongoDB — документная база, у неё нет жёсткой схемы, поэтому «коллекция товаров пользователя» там живёт отлично: список объектов разной структуры, вложенность, теги. Подключение проверяйте через `client.admin.command("ping")` — как `r.ping()` у Redis.

Роуты в `main.py`:

```python
from services.mongo_stats import add_item_to_collection, get_user_collection

@app.post("/users/{user_id}/collection/")
def add_collection_item(user_id: int, name: str, description: str, price: float):
    item = add_item_to_collection(user_id, name, description, price)
    return {"item": {k: str(v) for k, v in item.items()}}

@app.get("/users/{user_id}/collection/")
def read_user_collection(user_id: int):
    return {"items": get_user_collection(user_id)}
```

## Шаг 2. Redis как прослойка к базе (кэш)

Идея: чтение коллекции из Mongo каждый раз — дорого по сети. Кладём результат в Redis на короткое время, а при изменении — сбрасываем. TTL — ключевой инструмент здесь, у вас он уже знаком по `r.set(..., ex=60)`:

```python
# services/collection_cache.py
import json
from services.redis_stats import r
from services.mongo_stats import get_user_collection, COLLECTION_TTL

COLLECTION_TTL = 30  # секунд


def get_collection_cached(user_id: int) -> list[dict]:
    cache_key = f"collection:{user_id}"

    cached = r.get(cache_key)
    if cached is not None:
        return json.loads(cached)          # попадание в кэш — Mongo не трогаем

    items = get_user_collection(user_id)   # промах — идём в базу
    r.set(cache_key, json.dumps(items), ex=COLLECTION_TTL)
    return items


def invalidate_collection(user_id: int):
    """Сбрасываем кэш после любого изменения данных."""
    r.delete(f"collection:{user_id}")
```

И в роутах: `GET` вызывает `get_collection_cached`, а `POST`/`DELETE` после записи в Mongo вызывает `invalidate_collection(user_id)`. Это классическая связка «write-through invalidation» — и главное правило с кэшем: **инвалидация обязательна при каждой записи**, иначе пользователь увидит свою коллекцию с опозданием на TTL.

Обратите внимание на структуру: в Redis ложим список как JSON-строку. Для сложных объектов это норм; Redis-хэши удобны, когда объект плоский.

## Шаг 3. MySQL без ORM (python-mysql)

Ставим `pip install mysql-connector-python` (или `pymysql` — второй проще ставится). Голый SQL полезно написать руками хотя бы раз, чтобы понимать, что потом делает ORM:

```python
# services/mysql_db.py
import mysql.connector
from mysql.connector import pooling

# Пул соединений — аналог пула redis-py, чтобы не открывать коннект на каждый запрос
pool = pooling.MySQLConnectionPool(
    pool_name="app_pool",
    pool_size=5,
    host="localhost",
    user="app_user",
    password="app_password",
    database="app_db",
)

def init_mysql():
    conn = pool.get_connection()
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INT AUTO_INCREMENT PRIMARY KEY,
            name VARCHAR(100) NOT NULL,
            email VARCHAR(255) UNIQUE NOT NULL
        )
    """)
    conn.commit()
    cur.close()
    conn.close()


def create_user(name: str, email: str) -> int:
    conn = pool.get_connection()
    cur = conn.cursor()
    # %s — параметризованный запрос. Никогда не подставляйте значения через f-строку!
    cur.execute("INSERT INTO users (name, email) VALUES (%s, %s)", (name, email))
    conn.commit()
    user_id = cur.lastrowid
    cur.close()
    conn.close()
    return user_id


def get_user(user_id: int) -> dict | None:
    conn = pool.get_connection()
    cur = conn.cursor(dictionary=True)  # результат — сразу словари, а не кортежи
    cur.execute("SELECT id, name, email FROM users WHERE id = %s", (user_id,))
    user = cur.fetchone()
    cur.close()
    conn.close()
    return user
```

Три вещи, на которых все спотыкаются: **коммит** (`INSERT` без `conn.commit()` молча откатится), **параметризация** (защита от SQL-инъекций), **обязательное закрытие** коннекта — как и с SQLAlchemy-сессией, лучше завернуть в ту же зависимость `get_db`-стиля.

## Шаг 4. MySQL через ORM

Теперь то же самое, но уже знакомым вам SQLAlchemy, только драйвер MySQL: `pip install mysql-connector-python` (SQLAlchemy умеет с ним работать) и URL:

```python
SQLALCHEMY_DATABASE_URL = "mysql+mysqlconnector://app_user:app_password@localhost:3306/app_db"
# с pymysql: "mysql+pymysql://..."
```

Модель:

```python
from sqlalchemy import Column, Integer, String

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
```

Вся механика (`SessionLocal`, `Base.metadata.create_all`, `Depends(get_db)`) остаётся той же, что у вас со SQLite — меняется только URL. Это и есть главная ценность ORM: вы уже умеете с ней работать, а база под капотом другая.

## Шаг 5. Как это всё работает вместе

Финальная картина для задачи «пользователи и их коллекции товаров»:

```
Клиент → FastAPI
              ├─ MySQL (users)      — учётные записи, связи, целостность
              ├─ MongoDB (коллекции) — товары, гибкие документы
              └─ Redis              — кэш чтений + счётчики (уже есть)
```

Разделение осмысленное: у **MySQL** — строгая схема, уникальный email, транзакции; у **MongoDB** — товары, которые могут отличаться по структуре (у кроссовок есть размер, у книги — автор); **Redis** — быстрые чтения. Тот же кэш с шага 2 работает и для пользователя из MySQL: ключ `user:{id}`.

По шагам реализации:

1. Модуль Mongo + роуты коллекций — самое простое, начните с него.
2. Кэш Redis поверх Mongo — научитесь инвалидации.
3. Голый MySQL — почувствуете SQL и пулы.
4. ORM-версия MySQL + модель `User`.
5. Связка: `POST /users/{id}/collection` кладёт товар в Mongo и сбрасывает кэш; `GET` достаёт пользователя из MySQL, товары — из Mongo через Redis-кэш.


