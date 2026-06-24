# Microservices and Web API with Python — วันที่ 2: Security, Testing, Containerization และก้าวสู่ Microservices

**หลักสูตรอบรม: Microservices and Web API with Python**
**บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด (IT Genius Engineering Co., Ltd.)**
**วันที่ 2: Authentication, Testing, Docker & Microservices (Async)**
วันที่: 26 มิถุนายน 2569 | เวลา 09:00–16:00 น. | อบรมออนไลน์ผ่าน Zoom

---

## 🎯 วัตถุประสงค์การเรียนรู้ประจำวัน

เมื่อจบการอบรมวันที่ 2 ผู้เรียนจะสามารถ:

1. อธิบายความต่างของ Authentication กับ Authorization และทำระบบ Login ด้วย OAuth2 + JWT (async) ได้
2. ต่อยอดโครงสร้างโปรเจกต์แบบ Scalable (api/v1, core, db, models, schemas, services) ให้สมบูรณ์ได้
3. เขียน Unit Test และ Integration Test แบบ async สำหรับ API ด้วย pytest + httpx ได้
4. เขียน Dockerfile และใช้ Docker Compose รัน FastAPI ร่วมกับ PostgreSQL ได้
5. อธิบายหลักการแยกบริการ (Service Decomposition) และทำให้ 2 บริการสื่อสารกันผ่าน REST ได้
6. อธิบายแนวปฏิบัติที่ดีในการนำ API ขึ้นใช้งานจริง (Logging, Health Check, Config) ได้

> **หมายเหตุสำคัญ:** วันนี้เรา **ต่อยอดจากโปรเจกต์ `inventory-api`** ที่วางโครงสร้างแบบ scalable + Async SQLAlchemy ไว้เมื่อวาน โดยเพิ่มระบบความปลอดภัย ทำให้โครงสร้างสมบูรณ์ตามแนวทาง [fastapi-db](https://github.com/iamsamitdev/fastapi-db) เขียนชุดทดสอบ บรรจุลง Docker แล้วจบด้วยการแยกออกเป็น 2 Microservices ที่คุยกันได้จริง

---

## 🧭 กำหนดการวันที่ 2 (โดยสังเขป)

| เวลา | หัวข้อ |
|------|--------|
| 09:00–09:15 | ทบทวนวันที่ 1 + เตรียมความพร้อม |
| 09:15–10:30 | **Module 7** ระบบยืนยันตัวตนและความปลอดภัย (Auth & JWT) |
| 10:30–11:30 | **Module 8** โครงสร้างโปรเจกต์ Scalable และการเขียนโค้ดแบบมืออาชีพ |
| 11:30–12:00 | **Module 9 (ตอนต้น)** ความสำคัญและการตั้งค่าการทดสอบ |
| 12:00–13:00 | พักกลางวัน |
| 13:00–13:45 | **Module 9 (ต่อ)** เขียน Test แบบ async + **Workshop** |
| 13:45–14:45 | **Module 10** บรรจุแอปด้วย Docker + **Workshop Compose** |
| 14:45–15:45 | **Module 11** ก้าวสู่ Microservices + **Workshop แยกบริการ + Traefik Gateway** |
| 15:45–16:00 | **Module 12** Deployment Best Practices + สรุป + Posttest |

---

## 🔁 ทบทวนวันที่ 1 (Recap)

### เวลา 09:00–09:15 น.

เมื่อวานเราสร้าง `inventory-api` ที่วางโครงสร้างแบบ scalable (`app/api/v1`, `core`, `db`, `models`, `schemas`, `services`) มี CRUD ครบ ต่อ PostgreSQL ด้วย **Async SQLAlchemy** และทำ Migration ด้วย Alembic ก่อนเริ่มวันนี้ ตรวจให้แน่ใจว่า:

- ฐานข้อมูล PostgreSQL (container `inventory-db`) ยังรันอยู่ — ตรวจด้วย `docker ps`
- รัน `uv run uvicorn app.main:app --reload` แล้วเปิด `/scalar` ได้
- รัน `uv run alembic upgrade head` ผ่านเรียบร้อย

---

## 📚 Module 7: ระบบยืนยันตัวตนและความปลอดภัย (Authentication & Security)

### เวลา 09:15–10:30 น.

---

### 7.1 Authentication กับ Authorization ต่างกันอย่างไร

สองคำนี้มักสับสน แต่ความหมายต่างกันชัดเจน:

```
   Authentication (ยืนยันตัวตน)            Authorization (ตรวจสิทธิ์)
   ┌──────────────────────────┐           ┌──────────────────────────┐
   │  "คุณคือใคร?"             │           │  "คุณทำสิ่งนี้ได้ไหม?"     │
   │  ตรวจ username/password   │   ──►     │  ตรวจ role/permission     │
   │  → ออก Token ให้          │           │  → อนุญาต/ปฏิเสธ          │
   └──────────────────────────┘           └──────────────────────────┘
```

| ประเด็น | Authentication | Authorization |
|---------|----------------|---------------|
| คำถาม | คุณเป็นใคร | คุณมีสิทธิ์ทำอะไร |
| เกิดเมื่อ | ตอนล็อกอิน | ทุกครั้งที่เข้าถึงทรัพยากร |
| ตัวอย่าง | ใส่รหัสผ่านถูกต้อง | admin ลบสินค้าได้ แต่ user ทั่วไปไม่ได้ |

### 7.2 เตรียม Library และโครงสร้างไฟล์ของระบบ Auth

```bash
# ติดตั้ง library ที่เกี่ยวกับ Auth ด้วย UV
uv add "passlib[bcrypt]" "python-jose[cryptography]" python-multipart
```

ไฟล์ที่เกี่ยวข้องกับ Auth จะวางตามโครงสร้าง scalable เดิม:

```
app/
├── core/
│   ├── config.py        # เพิ่ม secret_key, algorithm, token expire
│   └── security.py      # ★ hash/verify password, สร้าง/ตรวจ JWT, get_current_user
├── models/user.py       # ★ ตาราง User
├── schemas/user.py      # ★ Schema ของ User / Token
├── services/user_service.py   # ★ logic สมัคร/ค้นหา user
└── api/v1/endpoints/auth.py    # ★ endpoint /login, /register
```

เพิ่มค่าตั้งค่าของ Auth ใน `core/config.py`:

```python
# app/core/config.py (เพิ่มฟิลด์)
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    api_v1_prefix: str = "/api/v1"
    secret_key: str = "change-this-in-production"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

### 7.3 การเข้ารหัสรหัสผ่านและ JWT (core/security.py)

**ห้ามเก็บรหัสผ่านเป็นข้อความธรรมดาเด็ดขาด** ต้อง **hash** ก่อนเก็บลงฐานข้อมูลด้วย **bcrypt** และออก **JWT** เมื่อล็อกอินสำเร็จ

```python
# app/core/security.py
from datetime import datetime, timedelta, timezone

from passlib.context import CryptContext
from jose import jwt

from app.core.config import settings

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(plain: str) -> str:
    """แปลงรหัสผ่านเป็น hash ก่อนเก็บลงฐานข้อมูล"""
    return pwd_context.hash(plain)


def verify_password(plain: str, hashed: str) -> bool:
    """ตรวจว่ารหัสที่กรอกตรงกับ hash ที่เก็บไว้หรือไม่"""
    return pwd_context.verify(plain, hashed)


def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.access_token_expire_minutes)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, settings.secret_key, algorithm=settings.algorithm)
```

> ⚠️ **ทำไมต้อง hash ไม่ใช่ encrypt:** การ encrypt ถอดกลับได้ แต่การ hash ออกแบบให้ถอดกลับไม่ได้ (one-way) ต่อให้ฐานข้อมูลรั่วไหล ผู้โจมตีก็ไม่ได้รหัสผ่านจริง bcrypt ยังเติม "salt" และตั้งใจให้คำนวณช้าเพื่อกัน brute-force

**JWT (JSON Web Token)** คือ token ที่บรรจุข้อมูลผู้ใช้ในตัวเอง เซ็นชื่อด้วยกุญแจลับของเซิร์ฟเวอร์ จึงตรวจสอบได้โดยไม่ต้องเก็บ session ฝั่งเซิร์ฟเวอร์ (เหมาะกับ Microservices) โครงสร้างแบ่งเป็น 3 ส่วนคั่นด้วยจุด:

```
   Header               Payload                    Signature
   ┌──────────┐    .    ┌────────────────┐    .    ┌──────────────┐
   │ alg, typ │         │ sub, exp, role │         │ ลายเซ็นลับ    │
   └──────────┘         └────────────────┘         └──────────────┘
   eyJhbGci...    .     eyJzdWIiOiI...     .       SflKxwRJSM...
```

### 7.4 Model, Schema และ Service ของ User

```python
# app/models/user.py
from sqlalchemy.orm import Mapped, mapped_column
from app.models.base_class import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(unique=True, index=True)
    hashed_password: Mapped[str]
```

```python
# app/schemas/user.py
from pydantic import BaseModel, ConfigDict


class UserCreate(BaseModel):
    username: str
    password: str


class UserResponse(BaseModel):
    id: int
    username: str
    model_config = ConfigDict(from_attributes=True)


class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"
```

```python
# app/services/user_service.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.user import User
from app.schemas.user import UserCreate
from app.core.security import hash_password


class UserService:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_by_username(self, username: str) -> User | None:
        result = await self.db.execute(select(User).where(User.username == username))
        return result.scalar_one_or_none()

    async def create(self, payload: UserCreate) -> User:
        user = User(
            username=payload.username,
            hashed_password=hash_password(payload.password),
        )
        self.db.add(user)
        await self.db.commit()
        await self.db.refresh(user)
        return user
```

### 7.5 Login Endpoint และ get_current_user

ใช้ `OAuth2PasswordRequestForm` รับ username/password และ `OAuth2PasswordBearer` สำหรับดึง token จาก header

```python
# app/api/v1/endpoints/auth.py
from fastapi import APIRouter, Depends, HTTPException
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.schemas.user import Token, UserCreate, UserResponse
from app.services.user_service import UserService
from app.core.security import verify_password, create_access_token

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/register", response_model=UserResponse, status_code=201)
async def register(payload: UserCreate, db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    if await service.get_by_username(payload.username):
        raise HTTPException(status_code=409, detail="มีชื่อผู้ใช้นี้แล้ว")
    return await service.create(payload)


@router.post("/login", response_model=Token)
async def login(form: OAuth2PasswordRequestForm = Depends(), db: AsyncSession = Depends(get_db)):
    user = await UserService(db).get_by_username(form.username)
    if user is None or not verify_password(form.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง")
    token = create_access_token({"sub": user.username})
    return Token(access_token=token)
```

สร้าง dependency `get_current_user` (วางไว้ใน `core/security.py`) เพื่อถอดรหัส JWT แล้วคืนผู้ใช้ปัจจุบัน:

```python
# app/core/security.py (เพิ่ม)
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer
from jose import jwt, JWTError
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.models.user import User

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")


async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    credentials_error = HTTPException(status_code=401, detail="ตรวจสอบสิทธิ์ไม่ผ่าน")
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
        username = payload.get("sub")
        if username is None:
            raise credentials_error
    except JWTError:
        raise credentials_error

    from app.services.user_service import UserService
    user = await UserService(db).get_by_username(username)
    if user is None:
        raise credentials_error
    return user
```

### 7.6 Workshop 7 — เพิ่มระบบ Login และป้องกัน API ด้วย JWT

> **โจทย์:** ทำให้การ "สร้าง/ลบสินค้า" ต้องล็อกอินก่อน ส่วนการ "ดูสินค้า" ยังเปิดสาธารณะ

```python
# app/api/v1/endpoints/products.py (เพิ่มการป้องกัน)
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.core.security import get_current_user
from app.models.user import User
from app.schemas.product import ProductCreate, ProductResponse
from app.services.product_service import ProductService

router = APIRouter(prefix="/products", tags=["products"])


# ดูสินค้า — ไม่ต้องล็อกอิน (สาธารณะ)
@router.get("", response_model=list[ProductResponse])
async def list_products(skip: int = 0, limit: int = 10, db: AsyncSession = Depends(get_db)):
    return await ProductService(db).list(skip, limit)


# สร้างสินค้า — ต้องล็อกอิน (ฉีด current_user เข้ามา)
@router.post("", response_model=ProductResponse, status_code=201)
async def create_product(
    payload: ProductCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    return await ProductService(db).create(payload)
```

> ✅ **ทดสอบในหน้า Scalar:** เปิด `/scalar` นำ `access_token` ที่ได้จาก `POST /api/v1/auth/login` มาใส่ในช่อง **Bearer Token** (หรือกดปุ่ม Authorize) จากนั้น endpoint ที่ป้องกันไว้จะแนบ token ให้อัตโนมัติ ลองเรียก `POST /api/v1/products` โดยไม่ใส่ token จะได้ `401` ทันที

| Endpoint | ต้องล็อกอิน | สิทธิ์ |
|----------|-------------|--------|
| `GET /api/v1/products` | ❌ | สาธารณะ |
| `POST /api/v1/products` | ✅ | ผู้ใช้ที่ล็อกอิน |
| `DELETE /api/v1/products/{id}` | ✅ | ผู้ใช้ที่ล็อกอิน |

---

## 📚 Module 8: โครงสร้างโปรเจกต์ Scalable และการเขียนโค้ดแบบมืออาชีพ

### เวลา 10:30–11:30 น.

---

### 8.1 ทบทวน Layered Architecture ที่เราใช้

ตลอด 2 วันเราวางโครงสร้างแบบแยกชั้นความรับผิดชอบ ทำให้แต่ละส่วนแก้ไข/ทดสอบ/แทนที่ได้อิสระ

```
   HTTP Request
        │
        ▼
   ┌─────────────────────┐   รับ/ตอบ HTTP, validate
   │  api/v1/endpoints   │   (ไม่มี logic ธุรกิจ)
   └─────┬───────────────┘
         ▼
   ┌─────────────────────┐   logic ธุรกิจ + คุยกับฐานข้อมูล (async)
   │     services        │
   └─────┬───────────────┘
         ▼
   ┌─────────────────────┐   ตารางในฐานข้อมูล (SQLAlchemy)
   │      models         │
   └─────────────────────┘

   schemas → ตรวจ/จัดรูปข้อมูลเข้า-ออก    core → config + security    db → engine/session
```

### 8.2 โครงสร้างโปรเจกต์ฉบับสมบูรณ์ (อ้างอิง fastapi-db)

```
inventory-api/
├── alembic/                    # Migration (async template)
├── app/
│   ├── __init__.py
│   ├── main.py                 # Entry Point + Scalar + include api_router
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── api.py          # รวม Router ทั้งหมดของ v1
│   │       └── endpoints/
│   │           ├── __init__.py
│   │           ├── products.py
│   │           ├── categories.py
│   │           └── auth.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py           # โหลด Environment Variables (.env)
│   │   └── security.py         # hash/JWT/get_current_user
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py             # รวม Model ทั้งหมดให้ Alembic เห็น
│   │   └── session.py          # Async Engine + Session
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base_class.py       # Base Class สำหรับ Model
│   │   ├── product.py
│   │   ├── category.py
│   │   └── user.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── product.py
│   │   └── user.py
│   └── services/
│       ├── __init__.py
│       ├── product_service.py
│       └── user_service.py
├── tests/                      # ชุดทดสอบ (Module 9)
├── alembic.ini
├── .env / .env.example
├── .gitignore
├── Dockerfile                  # (Module 10)
├── docker-compose.yml          # (Module 10)
├── pyproject.toml
└── uv.lock
```

> 💡 **หมายเหตุเรื่อง Repository Pattern:** โปรเจกต์ตัวอย่างนี้รวม logic การคุยฐานข้อมูลไว้ในชั้น **service** เลย (service ทำงานกับ DB โดยตรง) ซึ่งเหมาะกับระบบขนาดเล็ก-กลาง ถ้าระบบใหญ่ขึ้นและต้องการสลับแหล่งข้อมูลหรือ mock ในการทดสอบได้ง่าย สามารถเพิ่มชั้น **repository** คั่นระหว่าง service กับ model ได้ในภายหลัง (เป็น optional)

### 8.3 รวม Router ทุก endpoint ที่ api/v1/api.py

```python
# app/api/v1/api.py
from fastapi import APIRouter
from app.api.v1.endpoints import products, categories, auth

api_router = APIRouter()
api_router.include_router(auth.router)
api_router.include_router(products.router)
api_router.include_router(categories.router)
```

### 8.4 จัดการค่าตั้งค่าด้วย Environment Variables

ทุกค่าลับ/ค่าตามสภาพแวดล้อมอยู่ใน `.env` และอ่านผ่าน `core/config.py` (ทำไว้แล้วใน Module 5/7) ส่วน `.env.example` ใช้เป็นแม่แบบให้เพื่อนร่วมทีม

```bash
# .env.example (commit ขึ้น git ได้ ใส่ค่าตัวอย่าง ไม่มีความลับจริง)
DATABASE_URL=postgresql+asyncpg://admin:secret@localhost:5432/inventory
SECRET_KEY=replace-with-strong-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### 8.5 ทำไมทั้งระบบเป็น Asynchronous

เพราะเราใช้ Async SQLAlchemy ทุก endpoint จึงเป็น `async def` และทุกการคุยฐานข้อมูลใช้ `await` ซึ่งช่วยให้เซิร์ฟเวอร์รับคำขอจำนวนมากพร้อมกันได้โดยไม่ต้องรอ query เสร็จทีละอัน

```python
import httpx


# async — เหมาะกับงาน I/O ที่รอผลภายนอก (เรียก API อื่น, query ฐานข้อมูล)
@router.get("/external-price")
async def fetch_external_price(sku: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(f"https://example.com/price/{sku}")
    return response.json()
```

> ⚠️ **ข้อควรระวังสำคัญ:** ห้ามเรียกฟังก์ชันที่ "บล็อก" (blocking) เช่น `time.sleep()` หรือ query ฐานข้อมูลแบบ sync ไว้ใน `async def` เพราะจะหยุดทั้ง event loop ทำให้ทั้งระบบช้า — งานที่บล็อกจริง ๆ ให้ใช้ `await asyncio.to_thread(...)` หรือแยกเป็น background task

---

## 📚 Module 9: การทดสอบ API อัตโนมัติ (Automated Testing)

### เวลา 11:30–13:45 น. (คั่นด้วยพักกลางวัน)

---

### 9.1 ความสำคัญของ Automated Testing

การทดสอบด้วยมือ (กดใน Scalar ทีละครั้ง) ไม่ยั่งยืนเมื่อระบบโต **Automated Testing** ช่วยให้มั่นใจว่าโค้ดเดิมยังทำงานถูกต้องหลังแก้ไข (กัน regression) และเป็นเอกสารที่ "รันได้จริง"

```
   พีระมิดการทดสอบ (Testing Pyramid)
            ▲
           ╱ ╲      E2E Test  (น้อย, ช้า, ครอบคลุมทั้งระบบ)
          ╱───╲
         ╱     ╲    Integration Test (ปานกลาง, ทดสอบหลายส่วนรวมกัน)
        ╱───────╲
       ╱  Unit   ╲  Unit Test (เยอะ, เร็ว, ทดสอบทีละหน่วย)
      ╱───────────╲
```

### 9.2 ติดตั้งและตั้งค่า pytest (สำหรับ async)

```bash
# ติดตั้งเป็น dev dependency — เพิ่ม aiosqlite + pytest-asyncio สำหรับเทสต์แบบ async
uv add --dev pytest pytest-asyncio httpx aiosqlite
```

### 9.3 เขียน Unit Test แรก

```python
# tests/test_security.py
from app.core.security import hash_password, verify_password


def test_password_hash_and_verify():
    plain = "mypassword123"
    hashed = hash_password(plain)

    assert hashed != plain                               # hash ต้องไม่เท่ากับข้อความเดิม
    assert verify_password(plain, hashed) is True        # รหัสถูกต้อง → True
    assert verify_password("wrongpassword", hashed) is False   # รหัสผิด → False
```

รันชุดทดสอบ:

```bash
uv run pytest -v
```

### 9.4 จัดการฐานข้อมูลทดสอบและ override get_db (conftest.py)

เทสต์ไม่ควรแตะฐานข้อมูลจริง เราใช้ **SQLite แบบ async (aiosqlite)** ในหน่วยความจำ แล้ว **override dependency** `get_db` ด้วย fixture ของ pytest

```python
# tests/conftest.py
import pytest
import pytest_asyncio
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

from app.main import app
from app.models.base_class import Base
from app.db.session import get_db

# ฐานข้อมูลทดสอบแยก (in-memory, async)
test_engine = create_async_engine("sqlite+aiosqlite:///:memory:")
TestingSession = async_sessionmaker(bind=test_engine, expire_on_commit=False)


@pytest_asyncio.fixture
async def client():
    # สร้างตารางก่อนเทสต์
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    async def override_get_db():
        async with TestingSession() as session:
            yield session

    app.dependency_overrides[get_db] = override_get_db

    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac

    app.dependency_overrides.clear()
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
```

### 9.5 ทดสอบ Endpoint แบบ async

```python
# tests/test_products_api.py
import pytest


@pytest.mark.asyncio
async def test_health_check(client):
    response = await client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}


@pytest.mark.asyncio
async def test_list_products_is_public(client):
    response = await client.get("/api/v1/products")
    assert response.status_code == 200
    assert isinstance(response.json(), list)


@pytest.mark.asyncio
async def test_create_product_requires_auth(client):
    # ไม่แนบ token → ต้องถูกปฏิเสธ
    response = await client.post("/api/v1/products", json={"name": "ทดสอบ", "price": 100})
    assert response.status_code == 401
```

### 9.6 Workshop 9 — เขียนชุดทดสอบ flow สมัคร–ล็อกอิน–สร้างสินค้า

> **โจทย์:** เขียนเทสต์ครอบคลุม flow: สมัครผู้ใช้ → ล็อกอินได้ token → สร้างสินค้า → ดึงสินค้านั้นกลับมา

```python
# tests/test_product_flow.py
import pytest


@pytest.mark.asyncio
async def test_create_and_read_product(client):
    # 1) สมัครและล็อกอิน
    await client.post("/api/v1/auth/register", json={"username": "tester", "password": "pass1234"})
    login = await client.post(
        "/api/v1/auth/login",
        data={"username": "tester", "password": "pass1234"},
    )
    token = login.json()["access_token"]
    headers = {"Authorization": f"Bearer {token}"}

    # 2) สร้างสินค้า
    create_resp = await client.post(
        "/api/v1/products",
        json={"name": "คีย์บอร์ด", "price": 990, "stock": 10},
        headers=headers,
    )
    assert create_resp.status_code == 201
    product_id = create_resp.json()["id"]

    # 3) ดึงสินค้ากลับมาตรวจ
    get_resp = await client.get(f"/api/v1/products/{product_id}")
    assert get_resp.status_code == 200
    assert get_resp.json()["name"] == "คีย์บอร์ด"
```

| ประเภทเทสต์ | สิ่งที่ทดสอบ | ตัวอย่างในโปรเจกต์ |
|-------------|--------------|---------------------|
| Unit Test | ฟังก์ชันเดี่ยว ๆ | `hash_password`, `verify_password` |
| Integration Test | หลายส่วนทำงานร่วมกัน | สมัคร-ล็อกอิน-สร้างสินค้าผ่าน API |

---

## 📚 Module 10: บรรจุแอปพลิเคชันด้วย Docker (Containerization)

### เวลา 13:45–14:45 น.

---

### 10.1 แนวคิด Container และประโยชน์

**Container** คือการห่อแอปพร้อม dependency ทั้งหมดไว้ในกล่องเดียวที่รันได้เหมือนกันทุกเครื่อง แก้ปัญหาคลาสสิก "เครื่องผมรันได้ เครื่องคุณรันไม่ได้"

```
   เครื่อง Developer          เครื่อง Server (Production)
   ┌──────────────────┐       ┌──────────────────┐
   │ ┌──────────────┐ │       │ ┌──────────────┐ │
   │ │  Container   │ │  ⟶   │ │  Container   │ │   image เดียวกัน
   │ │ FastAPI+deps │ │       │ │ FastAPI+deps │ │   รันได้เหมือนกัน
   │ └──────────────┘ │       │ └──────────────┘ │
   └──────────────────┘       └──────────────────┘
```

### 10.2 เขียน Dockerfile สำหรับ FastAPI (ใช้ UV)

```dockerfile
# Dockerfile
FROM python:3.12-slim

# ติดตั้ง UV
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

WORKDIR /app

# คัดลอกไฟล์ dependency ก่อน เพื่อใช้ cache ตอน build
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

# คัดลอกซอร์สโค้ดที่เหลือ
COPY . .

# เปิดพอร์ตและสั่งรัน (entry point คือ app.main:app)
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> 💡 **เคล็ดลับ layer caching:** การ `COPY` ไฟล์ dependency แล้ว `uv sync` ก่อน คัดลอกซอร์สที่เหลือทีหลัง ทำให้ Docker ใช้ cache ชั้นติดตั้ง package ซ้ำได้ ไม่ต้องติดตั้งใหม่ทุกครั้งที่แก้โค้ด — build เร็วขึ้นมาก

### 10.3 ใช้ Docker Compose รัน FastAPI ร่วมกับ PostgreSQL

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: inventory
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: .
    environment:
      # ใช้ host เป็นชื่อ service "db" และ driver asyncpg
      DATABASE_URL: postgresql+asyncpg://admin:secret@db:5432/inventory
      SECRET_KEY: replace-with-strong-random-secret
    ports:
      - "8000:8000"
    depends_on:
      - db

volumes:
  pgdata:
```

> ⚠️ **จุดสำคัญเรื่อง host:** ใน `DATABASE_URL` ของ service `api` ใช้ host เป็น `db` (ชื่อ service) ไม่ใช่ `localhost` เพราะภายในเครือข่ายของ Compose แต่ละ container เห็นกันด้วยชื่อ service

### 10.4 Network, Volume และ Environment

| แนวคิด | หน้าที่ | ตัวอย่างในไฟล์ |
|--------|---------|----------------|
| Network | ให้ container คุยกันด้วยชื่อ service | `api` เรียก `db` ได้ |
| Volume | เก็บข้อมูลถาวร ไม่หายเมื่อ container ดับ | `pgdata` เก็บข้อมูล PostgreSQL |
| Environment | ส่งค่าตั้งค่า/ความลับเข้า container | `DATABASE_URL`, `SECRET_KEY` |

### 10.5 Workshop 10 — รันระบบทั้งหมดด้วย Docker Compose

> **โจทย์:** สั่งรัน API + PostgreSQL ทั้งระบบด้วยคำสั่งเดียว แล้วทดสอบเรียก API

```bash
# build แล้วรันทั้งระบบ (เพิ่ม -d เพื่อรันเบื้องหลัง)
docker compose up --build

# ดู container ที่กำลังรัน
docker compose ps

# ดู log ของ service api
docker compose logs -f api

# หยุดและลบ container ทั้งหมด
docker compose down
```

หลังระบบขึ้น ลองเปิด `http://localhost:8000/scalar` ทดสอบได้เหมือนรันบนเครื่องตรง ๆ แต่ตอนนี้ทั้ง API และฐานข้อมูลอยู่ใน container แล้ว

---

## 📚 Module 11: ก้าวสู่สถาปัตยกรรม Microservices

### เวลา 14:45–15:45 น.

---

### 11.1 หลักการแยกบริการ (Service Decomposition)

หัวใจของ Microservices คือการแบ่งระบบตาม **ขอบเขตธุรกิจ (Business Capability)** ไม่ใช่ตามเทคนิค แต่ละบริการควรเป็นเจ้าของข้อมูลตัวเอง (database per service) และทำงานได้อิสระ — โครงสร้าง `app/api/v1` ที่เราวางไว้ช่วยให้ "ยก" แต่ละ feature ออกไปเป็นบริการแยกได้ง่าย

```
   ระบบ Inventory เดิม (Monolith)        แยกเป็น 2 Microservices
   ┌────────────────────────┐            ┌──────────────┐   ┌──────────────┐
   │  Product + Order        │            │   Product    │   │    Order     │
   │  อยู่ในแอปเดียว           │    ⟶      │   Service    │◄──│   Service    │
   │  ฐานข้อมูลเดียว           │            │  (พอร์ต 8000) │   │ (พอร์ต 8001) │
   └────────────────────────┘            │   product_db │   │   order_db   │
                                          └──────────────┘   └──────────────┘
                                              เรียกผ่าน REST API
```

### 11.2 รูปแบบการสื่อสารระหว่างบริการ

| รูปแบบ | กลไก | เหมาะกับ | ตัวอย่าง |
|--------|------|----------|----------|
| **Synchronous** | REST/HTTP, gRPC | ต้องการคำตอบทันที | Order ถาม Product ว่าของมีสต็อกไหม |
| **Asynchronous** | Message Queue (RabbitMQ, Kafka) | งานที่รอได้/แจ้งเหตุการณ์ | Product แจ้ง event "สต็อกลด" ให้บริการอื่นรับไปทำต่อ |

### 11.3 API Gateway และ Service Discovery เบื้องต้น

```
                    ┌─────────────────┐
   Client  ───────► │   API Gateway   │  ← ประตูเดียวสู่ทุกบริการ
                    └────────┬────────┘     (จัดเส้นทาง, auth, rate limit)
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌─────────┐    ┌─────────┐    ┌─────────┐
        │ Product │    │  Order  │    │  User   │
        │ Service │    │ Service │    │ Service │
        └─────────┘    └─────────┘    └─────────┘
```

- **API Gateway** คือจุดเข้าเดียวที่รับคำขอจาก client แล้วกระจายไปยังบริการที่เกี่ยวข้อง รวมถึงทำหน้าที่ auth, rate limiting และรวม response
- **Service Discovery** คือระบบที่ให้บริการค้นหาที่อยู่ (host/port) ของกันและกันแบบอัตโนมัติ แทนการ hardcode ที่อยู่

### 11.4 Workshop 11.1 — แยกบริการเป็น 2 Service สื่อสารกันผ่าน REST

> **โจทย์:** สร้าง **Order Service** แยกออกมา เมื่อมีการสั่งซื้อ ให้มันเรียก **Product Service** (ที่ `/api/v1/products`) เพื่อตรวจสอบว่าสินค้ามีจริงและสต็อกพอ

```python
# order-service/app/api/v1/endpoints/orders.py
import httpx
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel

router = APIRouter(prefix="/orders", tags=["orders"])

# ที่อยู่ของ Product Service (ใช้ชื่อ service เมื่อรันใน Docker Compose)
PRODUCT_SERVICE_URL = "http://product-service:8000/api/v1"


class OrderCreate(BaseModel):
    product_id: int
    quantity: int


@router.post("", status_code=201)
async def create_order(order: OrderCreate):
    # 1) เรียก Product Service เพื่อตรวจสอบสินค้า (Synchronous REST call)
    async with httpx.AsyncClient() as client:
        try:
            resp = await client.get(f"{PRODUCT_SERVICE_URL}/products/{order.product_id}")
        except httpx.RequestError:
            raise HTTPException(status_code=503, detail="ไม่สามารถติดต่อ Product Service ได้")

    if resp.status_code == 404:
        raise HTTPException(status_code=404, detail="ไม่พบสินค้า")

    product = resp.json()

    # 2) ตรวจสต็อก (logic ของ Order Service เอง)
    if product["stock"] < order.quantity:
        raise HTTPException(status_code=409, detail="สินค้าในสต็อกไม่เพียงพอ")

    # 3) บันทึกคำสั่งซื้อ (ในฐานข้อมูลของ Order Service เอง)
    return {
        "order_id": 1,
        "product_id": order.product_id,
        "quantity": order.quantity,
        "status": "confirmed",
    }
```

### 11.5 Workshop 11.2 — วาง Traefik เป็น API Gateway หน้า 2 Service (Gateway + Discovery จริง)

ใน Workshop ก่อนหน้า client ต้องรู้พอร์ตของแต่ละบริการเอง (8000, 8001) และ Order Service ก็ hardcode ที่อยู่ Product Service ตอนนี้เราจะเพิ่ม **Traefik** เป็น **API Gateway** ที่เป็นประตูเดียว และทำหน้าที่ **Service Discovery** ให้อัตโนมัติ โดยไม่ต้องขึ้น Kubernetes

> 💡 **ทำไม Traefik:** Traefik อ่านรายการ container จาก **Docker socket** โดยตรง (Docker provider) เมื่อบริการใดติด label `traefik.enable=true` Traefik จะ **ค้นพบและลงทะเบียนเส้นทางให้เองทันที** (dynamic service discovery) เพิ่ม/ลบบริการได้โดยไม่ต้องแก้ค่า config ของ Gateway — นี่คือ Gateway + Discovery แบบเป็นรูปธรรมที่เห็นผลในเครื่อง dev

```
   ก่อนมี Gateway                          หลังมี Traefik Gateway
   client ต้องรู้พอร์ตเอง                    client เข้าทางเดียว (พอร์ต 80)
   ┌────────┐  :8000 ┌─────────────┐        ┌────────┐   ┌──────────────┐  routes
   │ client │ ─────► │ product-svc │        │ client │──►│   Traefik    │──┬─► product-svc
   │        │  :8001 ┌─────────────┐        │        │   │  (Gateway)   │  │   /api/v1/products
   │        │ ─────► │  order-svc  │        └────────┘   └──────────────┘  └─► order-svc
   └────────┘        └─────────────┘            อ่าน Docker socket → ค้นพบบริการเอง  /api/v1/orders
```

**ขั้นที่ 1 — ปรับ `docker-compose.yml` ให้มี Traefik อยู่หน้าทั้ง 2 บริการ:**

```yaml
# docker-compose.yml
services:
  gateway:
    image: traefik:v3.1
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"   # บริการต้อง opt-in ด้วย label เท่านั้น
      - "--entrypoints.web.address=:80"
      - "--api.dashboard=true"
      - "--api.insecure=true"        # เปิด dashboard ที่พอร์ต 8080 (ใช้เฉพาะตอน dev)
    ports:
      - "80:80"                       # ★ ทางเข้าเดียวสู่ทุกบริการ
      - "8080:8080"                   # Traefik dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro   # ★ ให้ Traefik ค้นพบบริการ

  product-service:
    build: ./product-service
    environment:
      DATABASE_URL: postgresql+asyncpg://admin:secret@db:5432/inventory
      SECRET_KEY: replace-with-strong-random-secret
    depends_on:
      - db
    labels:                           # ★ ไม่เปิด ports ตรง ๆ แล้ว เข้าได้ผ่าน Gateway เท่านั้น
      - "traefik.enable=true"
      - "traefik.http.routers.products.rule=PathPrefix(`/api/v1/products`)"
      - "traefik.http.routers.products.entrypoints=web"
      - "traefik.http.services.products.loadbalancer.server.port=8000"

  order-service:
    build: ./order-service
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.orders.rule=PathPrefix(`/api/v1/orders`)"
      - "traefik.http.routers.orders.entrypoints=web"
      - "traefik.http.services.orders.loadbalancer.server.port=8000"

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: inventory
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

**ขั้นที่ 2 — รันและทดสอบผ่าน Gateway (พอร์ต 80 ทางเดียว):**

```bash
# รันทั้งระบบ
docker compose up --build -d

# เรียก Product Service ผ่าน Gateway — สังเกตว่าไม่ต้องระบุพอร์ต 8000 แล้ว
curl http://localhost/api/v1/products

# เรียก Order Service ผ่าน Gateway ตัวเดียวกัน (พอร์ต 80 เหมือนกัน) — Traefik route ตาม path ให้เอง
curl -X POST http://localhost/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1, "quantity": 2}'

# เปิด Traefik Dashboard เพื่อดูเส้นทาง (routers/services) ที่ถูกค้นพบอัตโนมัติ
# http://localhost:8080
```

| สิ่งที่เปลี่ยนไป | ก่อนมี Gateway | หลังใช้ Traefik |
|------------------|----------------|------------------|
| ทางเข้าของ client | ต้องรู้พอร์ตของแต่ละบริการ (8000, 8001) | เข้าทางเดียว `localhost:80` |
| การจัดเส้นทาง | client เลือกเอง | Traefik route ตาม `PathPrefix` |
| Service Discovery | hardcode host/port | Traefik อ่าน Docker socket ค้นพบเอง |
| เพิ่มบริการใหม่ | แก้ทุกที่ที่อ้างถึง | แค่ใส่ label แล้ว Traefik รับรู้ทันที |

> 💡 **เหนือ-ใต้ vs ตะวันออก-ตะวันตก:** Gateway จัดการ traffic แบบ **North-South** (client → ระบบ) ส่วนการที่ Order Service เรียก Product Service ภายในยังเป็น **East-West** (service → service) ซึ่งใน Workshop ก่อนหน้าใช้ Docker DNS (`http://product-service:8000/api/v1`) อยู่แล้ว ทั้งสองแบบทำงานร่วมกันได้ และจะเปลี่ยนให้เรียกผ่าน Gateway ก็ได้เช่นกัน

> ✅ **อยากได้ path สั้น `/products` แทน `/api/v1/products`?** เพิ่ม middleware แบบ StripPrefix ได้ เช่น ตั้ง label `traefik.http.middlewares.stripapi.stripprefix.prefixes=/gateway` แล้วผูกเข้ากับ router เพื่อให้ Traefik ตัด prefix ออกก่อนส่งต่อให้บริการปลายทาง (เป็นหัวข้อต่อยอด)

> 📌 **อ้างอิงเอกสารทางการ:** Traefik Docker provider และการตั้ง routing ด้วย label ดูได้ที่ doc.traefik.io/traefik (หัวข้อ Providers → Docker และ Routing → Routers)

### 11.6 ความท้าทายของ Microservices

| ความท้าทาย | คำอธิบาย | แนวทางรับมือ |
|------------|----------|--------------|
| Data Consistency | ข้อมูลกระจายหลายฐาน รักษาความสอดคล้องยาก | Saga Pattern, Eventual Consistency |
| การติดตามปัญหา | error เกิดข้ามหลายบริการ | Centralized Logging, Distributed Tracing |
| Network ไม่น่าเชื่อถือ | การเรียกข้ามบริการอาจล้มเหลว | Timeout, Retry, Circuit Breaker |
| การ Monitoring | ต้องดูสุขภาพหลายบริการพร้อมกัน | Health Check, Metrics Dashboard |

---

## 📚 Module 12: แนวทางการนำขึ้นใช้งานจริงและสรุปหลักสูตร

### เวลา 15:45–16:00 น.

---

### 12.1 Deployment Best Practices

| แนวปฏิบัติ | เหตุผล |
|------------|--------|
| แยก config ออกจากโค้ด | ใช้ image เดียวกันได้ทุก environment (dev/staging/prod) |
| ไม่เก็บความลับในโค้ด | ใช้ Environment Variables หรือ Secret Manager |
| รัน migration แยกจากการ start app | ควบคุมการเปลี่ยนแปลงฐานข้อมูลได้ชัดเจน |
| ใช้หลาย worker | `uvicorn --workers 4` หรือใช้ Gunicorn + Uvicorn worker |
| ปิด `--reload` ใน production | reload มีไว้สำหรับ dev เท่านั้น |

### 12.2 Logging, Health Check และ Configuration

```python
# app/main.py — health check ที่ตรวจการเชื่อมต่อฐานข้อมูลด้วย (async)
from fastapi import Depends, HTTPException
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession
from app.db.session import get_db


@app.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)):
    try:
        await db.execute(text("SELECT 1"))
        return {"status": "ok", "database": "connected"}
    except Exception:
        raise HTTPException(status_code=503, detail="ฐานข้อมูลไม่พร้อมใช้งาน")
```

> 💡 **ทำไม Health Check สำคัญ:** ระบบจัดการ container (เช่น Kubernetes, Docker Swarm) ใช้ health check ตัดสินใจว่าจะส่ง traffic เข้าบริการหรือไม่ และจะรีสตาร์ทบริการที่ไม่ตอบสนองให้อัตโนมัติ

### 12.3 แนวทางการศึกษาต่อยอด

```
   เส้นทางต่อยอดจากหลักสูตรนี้
   FastAPI + Async (เก่งแล้ว)
        │
        ├──► Kubernetes (K8s)       ← จัดการ container ระดับ production scale
        ├──► CI/CD (GitHub Actions)  ← ทดสอบ + deploy อัตโนมัติ
        ├──► Message Broker          ← RabbitMQ / Kafka สำหรับ async communication
        └──► Observability           ← Prometheus + Grafana, OpenTelemetry
```

### 12.4 สรุปภาพรวมหลักสูตรและถาม-ตอบ

ตลอด 2 วันเราพัฒนา `inventory-api` จากศูนย์ บนโครงสร้าง scalable (api/v1, core, db, models, schemas, services) ด้วย Async SQLAlchemy จนกลายเป็นระบบที่มีความปลอดภัย ทดสอบได้ บรรจุลง Docker และแยกเป็น Microservices ได้จริง ช่วงท้ายเปิดให้ถาม-ตอบและทบทวนจุดที่ยังไม่ชัดเจน

---

## 📁 โครงสร้างไฟล์สรุปวันที่ 2

```
inventory-microservices/
├── product-service/             ← บริการสินค้า (จาก inventory-api วันที่ 1)
│   ├── app/
│   │   ├── main.py              ← Scalar + include api_router
│   │   ├── api/v1/
│   │   │   ├── api.py
│   │   │   └── endpoints/       ← products.py, categories.py, auth.py
│   │   ├── core/                ← config.py, security.py (Module 7)
│   │   ├── db/                  ← session.py (async), base.py
│   │   ├── models/              ← base_class.py, product.py, user.py
│   │   ├── schemas/             ← product.py, user.py
│   │   └── services/            ← product_service.py, user_service.py
│   ├── tests/                   ← ชุดทดสอบ async (Module 9)
│   ├── Dockerfile               ← (Module 10)
│   └── pyproject.toml
├── order-service/               ← บริการคำสั่งซื้อ (Module 11)
│   ├── app/
│   │   ├── main.py
│   │   └── api/v1/endpoints/orders.py
│   ├── Dockerfile
│   └── pyproject.toml
└── docker-compose.yml           ← Traefik (Gateway) + ทุกบริการ + ฐานข้อมูล (Module 10–11)
```

---

## 📝 สรุปประจำวันที่ 2

| หัวข้อ | สิ่งที่ทำได้แล้ว |
|--------|----------------|
| Module 7 — Auth & Security | hash รหัสผ่าน, สร้าง/ตรวจ JWT (core/security) และป้องกัน endpoint ด้วย Dependency |
| Module 8 — Project Structure | โครงสร้าง scalable เต็มรูป (api/v1, core, db, models, schemas, services) |
| Module 9 — Testing | เขียน Unit/Integration Test แบบ **async** ด้วย pytest + httpx + aiosqlite |
| Module 10 — Docker | เขียน Dockerfile และรัน FastAPI + PostgreSQL ด้วย Docker Compose |
| Module 11 — Microservices | แยกเป็น Product + Order Service สื่อสารผ่าน REST และวาง **Traefik เป็น API Gateway + Service Discovery** |
| Module 12 — Deployment | Best Practices, Health Check (async) และเส้นทางศึกษาต่อยอด |

### ✅ สิ่งที่ผู้เรียนได้รับเมื่อจบหลักสูตร

> - พัฒนา RESTful Web API ระดับใช้งานจริงด้วย FastAPI + Async PostgreSQL บนโครงสร้าง scalable ได้
> - โปรเจกต์ `inventory-api` ที่ทำเองตลอดหลักสูตร พร้อมต่อยอด
> - เข้าใจแนวคิดและแนวทางออกแบบระบบแบบ Microservices
> - ใบประกาศนียบัตรเมื่อผ่านการอบรมตามเกณฑ์

---

## ✅ ทดสอบหลังเรียน (Posttest)

ทำแบบทดสอบหลังเรียนแบบออนไลน์ตามลิงก์ที่วิทยากรแจ้ง เพื่อประเมินผลสัมฤทธิ์และเปรียบเทียบกับ Pretest

---

**💡 คำคมประจำวัน:**

> "Microservices ไม่ใช่เป้าหมาย แต่เป็นเครื่องมือ — แยกบริการเมื่อมีเหตุผลทางธุรกิจรองรับ ไม่ใช่เพราะมันเท่ ระบบที่ดีคือระบบที่เรียบง่ายที่สุดเท่าที่โจทย์อนุญาต"

---

*เอกสารจัดทำโดย: อาจารย์สามิตร โกยม | IT Genius Engineering Co., Ltd.*
*หลักสูตร Microservices and Web API with Python (2 วัน) | ปรับปรุงล่าสุด: มิถุนายน 2569 (อ้างอิงโครงสร้าง fastapi-db, Async SQLAlchemy)*
