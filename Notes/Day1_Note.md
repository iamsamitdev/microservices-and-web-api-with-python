# Microservices and Web API with Python — วันที่ 1: พัฒนา Web API ด้วย FastAPI และเชื่อมต่อ PostgreSQL

**หลักสูตรอบรม: Microservices and Web API with Python**
**บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด (IT Genius Engineering Co., Ltd.)**
**วันที่ 1: Build RESTful Web API with FastAPI & PostgreSQL (Async)**
วันที่: 25 มิถุนายน 2569 | เวลา 09:00–16:00 น. | อบรมออนไลน์ผ่าน Zoom

---

## 🎯 วัตถุประสงค์การเรียนรู้ประจำวัน

เมื่อจบการอบรมวันที่ 1 ผู้เรียนจะสามารถ:

1. อธิบายหลักการของ Web API, REST/RESTful และความแตกต่างระหว่างสถาปัตยกรรม Monolithic กับ Microservices ได้
2. เตรียมสภาพแวดล้อมและติดตั้ง FastAPI + Uvicorn ด้วย **UV** ได้อย่างถูกต้อง
3. สร้าง API endpoint ด้วย FastAPI โดยใช้ Path/Query Parameters, Request Body และ Pydantic Model ได้
4. กำหนด Response Model, Status Code และจัดการข้อผิดพลาดด้วย HTTPException ได้
5. วางโครงสร้างโปรเจกต์แบบ **Scalable** (api/v1, core, db, models, schemas, services) และเชื่อม PostgreSQL ผ่าน **Async SQLAlchemy 2.0** ได้
6. ทำ Database Migration ด้วย Alembic (async) และออกแบบความสัมพันธ์ของข้อมูล (One-to-Many, Many-to-Many) ได้

> **หมายเหตุสำคัญของหลักสูตรนี้:** หลักสูตรนี้ **ต่อยอดจาก Python for Programmers** โดยตรง เราใช้ **UV** จัดการ Python/package ต่อเนื่องจากหลักสูตรเดิม และสร้างโปรเจกต์เดียวร้อยเรียงตลอด 2 วัน คือ **ระบบจัดการสินค้าและคลัง (Inventory API)** โดยวางโครงสร้างโปรเจกต์แบบ **scalable ตั้งแต่ต้น** (อ้างอิงแนวทางจากโปรเจกต์ตัวอย่าง [github.com/iamsamitdev/fastapi-db](https://github.com/iamsamitdev/fastapi-db)) และใช้ **SQLAlchemy แบบ Async (asyncpg)** เพื่อให้รองรับงานจริงที่ต้องรับโหลดสูง

---

## 🧭 กำหนดการวันที่ 1 (โดยสังเขป)

| เวลา | หัวข้อ |
|------|--------|
| 09:00–09:30 | ทดสอบก่อนเรียน (Pretest) + แนะนำหลักสูตร |
| 09:30–10:15 | **Module 1** ภาพรวม Web API และ Microservices (Overview) |
| 10:15–11:00 | **Module 2** เตรียมสภาพแวดล้อมและเริ่มต้น FastAPI ด้วย UV |
| 11:00–12:00 | **Module 3** พื้นฐานการสร้าง API ด้วย FastAPI |
| 12:00–13:00 | พักกลางวัน |
| 13:00–13:45 | **Module 4** การจัดการ Request, Response และข้อผิดพลาด |
| 13:45–15:00 | **Module 5** โครงสร้าง Scalable + Async SQLAlchemy + **Workshop CRUD** |
| 15:00–16:00 | **Module 6** Migration ด้วย Alembic และความสัมพันธ์ของข้อมูล |

---

## ✅ ทดสอบก่อนเรียน (Pretest)

### เวลา 09:00–09:30 น.

ก่อนเริ่มเรียน ให้ผู้เรียนทำแบบทดสอบก่อนเรียนแบบออนไลน์ตามลิงก์ที่วิทยากรแจ้งในห้องอบรม เพื่อวัดพื้นฐานเดิมด้าน Python, OOP, SQL และ HTTP ผลการทดสอบนี้ **ไม่มีผลต่อการประเมิน** แต่ใช้เพื่อปรับจังหวะการสอนให้เหมาะกับกลุ่มผู้เรียน

---

## 📚 Module 1: ภาพรวม Web API และ Microservices (Overview)

### เวลา 09:30–10:15 น.

---

### 1.1 Web API คืออะไร และทำไมต้องมี

**API (Application Programming Interface)** คือ "สัญญา" ที่กำหนดวิธีให้โปรแกรมหนึ่งคุยกับอีกโปรแกรมหนึ่ง ส่วน **Web API** คือ API ที่สื่อสารกันผ่านโปรโตคอล HTTP บนเครือข่าย ทำให้แอปฝั่งหน้าบ้าน (Web, Mobile, IoT) หรือระบบอื่นเรียกใช้ข้อมูลและฟังก์ชันจากฝั่งเซิร์ฟเวอร์ได้โดยไม่ต้องรู้รายละเอียดภายใน

```
        ผู้ใช้/ระบบอื่น                Web API (FastAPI)            ฐานข้อมูล
   ┌──────────────────┐  HTTP Request  ┌──────────────────┐      ┌────────────┐
   │  Web Frontend    │ ─────────────► │                  │ ───► │            │
   │  Mobile App      │                │  รับคำขอ          │      │ PostgreSQL │
   │  IoT / Service   │ ◄───────────── │  ประมวลผล + ตอบ   │ ◄─── │            │
   └──────────────────┘  JSON Response └──────────────────┘      └────────────┘
```

> 💡 **แนวคิดหลัก:** API คือ "ประตูหน้าบ้าน" ของระบบ ผู้เรียกไม่จำเป็นต้องรู้ว่าเบื้องหลังใช้ภาษาอะไรหรือฐานข้อมูลใด ขอแค่ส่งคำขอตามรูปแบบที่ตกลงไว้ ก็ได้คำตอบกลับมา

### 1.2 หลักการของ REST และ RESTful API

**REST (Representational State Transfer)** เป็นรูปแบบการออกแบบ API ที่ใช้หลักการของ HTTP อย่างเต็มที่ API ที่ออกแบบตามหลัก REST เรียกว่า **RESTful API** มีหลักสำคัญคือ มอง "ทุกสิ่งเป็นทรัพยากร (Resource)" และเข้าถึงผ่าน URL ที่ชัดเจน

| หลักการ REST | คำอธิบาย | ตัวอย่าง |
|--------------|----------|----------|
| Resource-Based | ทุกอย่างคือทรัพยากร ระบุด้วย URL (เป็นคำนาม) | `/products`, `/products/5` |
| ใช้ HTTP Methods | กริยา (verb) อยู่ที่ method ไม่ใช่ URL | `GET /products` ไม่ใช่ `/getProducts` |
| Stateless | เซิร์ฟเวอร์ไม่จำสถานะของ client ระหว่างคำขอ | แต่ละ request มีข้อมูลครบในตัว |
| Representation | ส่งข้อมูลในรูปแบบมาตรฐาน (มัก JSON) | `{"id": 5, "name": "..."}` |

### 1.3 HTTP Methods, Status Codes และโครงสร้าง Request/Response

**HTTP Methods** ที่ใช้บ่อยในงาน RESTful API:

| Method | ความหมาย | ตัวอย่างการใช้ | ปลอดภัย/Idempotent |
|--------|----------|----------------|---------------------|
| `GET` | อ่านข้อมูล | `GET /products` ดูสินค้าทั้งหมด | ✅ / ✅ |
| `POST` | สร้างข้อมูลใหม่ | `POST /products` เพิ่มสินค้า | ❌ / ❌ |
| `PUT` | แก้ไข (แทนที่ทั้งก้อน) | `PUT /products/5` แก้สินค้า id 5 | ❌ / ✅ |
| `PATCH` | แก้ไขบางส่วน | `PATCH /products/5` แก้บางฟิลด์ | ❌ / ❌ |
| `DELETE` | ลบข้อมูล | `DELETE /products/5` ลบสินค้า | ❌ / ✅ |

**HTTP Status Codes** กลุ่มที่ต้องรู้:

```
2xx = สำเร็จ            3xx = เปลี่ยนเส้นทาง     4xx = ผิดที่ฝั่ง Client    5xx = ผิดที่ฝั่ง Server
┌────────────────┐     ┌────────────────┐     ┌────────────────────┐    ┌──────────────────┐
│ 200 OK         │     │ 301 Moved      │     │ 400 Bad Request    │    │ 500 Internal     │
│ 201 Created    │     │ 304 Not Modified│     │ 401 Unauthorized   │    │     Server Error │
│ 204 No Content │     │                │     │ 403 Forbidden      │    │ 503 Service      │
│                │     │                │     │ 404 Not Found      │    │     Unavailable  │
│                │     │                │     │ 422 Unprocessable  │    │                  │
└────────────────┘     └────────────────┘     └────────────────────┘    └──────────────────┘
```

โครงสร้างของ HTTP Request/Response ประกอบด้วย 3 ส่วนหลัก คือ **Start Line** (method + path หรือ status code), **Headers** (ข้อมูลเสริม เช่น `Content-Type`, `Authorization`) และ **Body** (เนื้อหาข้อมูล มักเป็น JSON)

```
ตัวอย่าง Request:                       ตัวอย่าง Response:
┌─────────────────────────────────┐    ┌─────────────────────────────────┐
│ POST /products HTTP/1.1         │    │ HTTP/1.1 201 Created            │
│ Host: api.example.com           │    │ Content-Type: application/json  │
│ Content-Type: application/json  │    │                                 │
│                                 │    │ {                               │
│ {                               │    │   "id": 5,                      │
│   "name": "คีย์บอร์ด",          │    │   "name": "คีย์บอร์ด",          │
│   "price": 990                  │    │   "price": 990                  │
│ }                               │    │ }                               │
└─────────────────────────────────┘    └─────────────────────────────────┘
```

### 1.4 Monolithic กับ Microservices ต่างกันอย่างไร

```
สถาปัตยกรรม Monolithic                    สถาปัตยกรรม Microservices
┌──────────────────────────┐              ┌─────────┐  ┌─────────┐  ┌─────────┐
│   แอปพลิเคชันก้อนเดียว     │              │ Product │  │  Order  │  │  User   │
│ ┌──────┐┌──────┐┌──────┐ │              │ Service │  │ Service │  │ Service │
│ │Product││Order ││ User │ │      ⟶      │  + DB   │  │  + DB   │  │  + DB   │
│ └──────┘└──────┘└──────┘ │              └────┬────┘  └────┬────┘  └────┬────┘
│      ฐานข้อมูลเดียว        │                   └───────────┴───────────┘
└──────────────────────────┘                        สื่อสารผ่าน API
```

| ประเด็น | Monolithic | Microservices |
|---------|-----------|---------------|
| การพัฒนาเริ่มต้น | ง่าย เริ่มได้เร็ว | ซับซ้อนกว่า ต้องวางระบบมากขึ้น |
| การ Deploy | deploy ทั้งก้อน | deploy แยกแต่ละบริการได้ |
| การ Scale | ต้อง scale ทั้งระบบ | scale เฉพาะบริการที่โหลดสูง |
| ความทนทาน | พังจุดเดียวกระทบทั้งระบบ | บริการหนึ่งล่ม บริการอื่นยังทำงานได้ |
| ทีมงาน | เหมาะกับทีมเล็ก | เหมาะกับหลายทีมพัฒนาขนาน |

> 💡 **ข้อแนะนำในทางปฏิบัติ:** อย่าเพิ่งรีบแยกเป็น Microservices ตั้งแต่วันแรก แนวทางที่ดีคือ **เริ่มจาก Monolith ที่ออกแบบดี** (well-structured monolith) แล้วค่อยแยกบริการเมื่อระบบโตและมีเหตุผลทางธุรกิจรองรับ ในหลักสูตรนี้เราจะทำตามเส้นทางนี้พอดี — และการวางโครงสร้างแบบ **layered + api versioning** ตั้งแต่ต้น จะช่วยให้แยกบริการในวันที่ 2 ทำได้ง่าย

### 1.5 ทำไมต้องเลือก FastAPI

**FastAPI** คือเฟรมเวิร์กสำหรับสร้าง Web API ด้วย Python ที่ออกแบบมาให้ทันสมัย เร็ว และลดข้อผิดพลาดด้วยการใช้ Type Hints

| จุดเด่น | รายละเอียด |
|---------|-----------|
| Performance สูง | สร้างบน Starlette + Pydantic ทำงานระดับเดียวกับ Node.js/Go |
| Async ในตัว | รองรับ `async`/`await` รับโหลดงาน I/O จำนวนมากได้ดี (หัวใจของหลักสูตรนี้) |
| Type Hints | ใช้ type hint ของ Python ตรวจสอบข้อมูลและช่วยเติมโค้ดอัตโนมัติ |
| เอกสารอัตโนมัติ | สร้าง OpenAPI Schema ให้เอง แสดงผลผ่าน Scalar ได้ทันที |
| Validation อัตโนมัติ | ตรวจความถูกต้องของข้อมูลด้วย Pydantic ตั้งแต่รับเข้า |

---

## 📚 Module 2: เตรียมสภาพแวดล้อมและเริ่มต้น FastAPI ด้วย UV

### เวลา 10:15–11:00 น.

> 💡 **หัวใจของ Module นี้:** ใช้ **UV** สร้างโปรเจกต์ `inventory-api` ติดตั้ง FastAPI + Uvicorn + Async stack วางโครงสร้างแบบ `app/` package และรันเซิร์ฟเวอร์ตัวแรกพร้อมเอกสาร API ด้วย Scalar

---

### 2.1 สร้างโปรเจกต์ใหม่ด้วย UV

```bash
# 1) สร้างโปรเจกต์ชื่อ inventory-api
uv init inventory-api

# 2) เข้าไปในโฟลเดอร์
cd inventory-api

# 3) ล็อกเวอร์ชัน Python ของโปรเจกต์ (แนะนำ 3.12)
uv python pin 3.12
```

### 2.2 ติดตั้ง FastAPI, Uvicorn และ Async stack

```bash
# FastAPI + Uvicorn + Async SQLAlchemy (asyncpg) + Pydantic Settings + Scalar
uv add "fastapi[standard]" uvicorn sqlalchemy asyncpg alembic pydantic-settings scalar-fastapi
```

หลังรัน UV จะอัปเดต `pyproject.toml` ให้อัตโนมัติ:

```toml
[project]
name = "inventory-api"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi[standard]>=0.115.0",
    "uvicorn>=0.30.0",
    "sqlalchemy>=2.0.0",
    "asyncpg>=0.30.0",
    "alembic>=1.13.0",
    "pydantic-settings>=2.0.0",
    "scalar-fastapi>=1.0.0",
]
```

> ⚠️ **ASGI vs WSGI:** Uvicorn เป็น **ASGI Server** (Asynchronous Server Gateway Interface) รองรับ asynchronous เต็มรูปแบบ ซึ่งเป็นหัวใจที่ทำให้ FastAPI + Async SQLAlchemy รับโหลดงาน I/O (เช่น query ฐานข้อมูล) ได้สูงโดยไม่บล็อกการทำงาน

### 2.3 วางโครงสร้างโปรเจกต์แบบ Scalable ตั้งแต่ต้น

แทนที่จะเขียนทุกอย่างไว้ในไฟล์เดียว เราวางโครงสร้างแบบ **layered + API versioning** ตั้งแต่แรก (อ้างอิงแนวทาง `fastapi-db`) เพื่อให้ขยายและแยกบริการได้ง่ายในภายหลัง:

```
inventory-api/
├── app/
│   ├── __init__.py
│   ├── main.py                 # จุดเริ่มต้น (Entry Point) + Scalar
│   ├── api/                    # ชั้น API Router
│   │   ├── __init__.py
│   │   └── v1/                 # แยกเวอร์ชัน API (เผื่ออนาคตมี v2)
│   │       ├── __init__.py
│   │       ├── api.py          # รวม Router ทั้งหมดของ v1
│   │       └── endpoints/      # แยกไฟล์ตาม Feature
│   │           ├── __init__.py
│   │           └── products.py
│   ├── core/                   # การตั้งค่าหลักของระบบ
│   │   ├── __init__.py
│   │   └── config.py           # โหลด Environment Variables (.env)
│   ├── db/                     # เกี่ยวกับ Database
│   │   ├── __init__.py
│   │   ├── base.py             # รวม Model ทั้งหมดให้ Alembic เห็น
│   │   └── session.py          # สร้าง Async Engine + Session
│   ├── models/                 # SQLAlchemy Models
│   │   ├── __init__.py
│   │   ├── base_class.py       # Base Class สำหรับ Model
│   │   └── product.py
│   ├── schemas/                # Pydantic Schemas (Request/Response)
│   │   ├── __init__.py
│   │   └── product.py
│   └── services/               # Business Logic (ทำงานกับ DB)
│       ├── __init__.py
│       └── product_service.py
├── .env                        # ความลับ (DB URL, Secret Key) — ห้าม commit
├── .env.example
├── pyproject.toml
└── uv.lock
```

> 💡 **ทำไมต้องแบบนี้ตั้งแต่ต้น:** การแยกเป็นชั้น `api` (รับ-ตอบ HTTP) / `services` (logic ธุรกิจ) / `models` (ตาราง) / `schemas` (ตรวจข้อมูล) ทำให้แต่ละส่วนแก้ไขและทดสอบแยกกันได้ ส่วน `api/v1/` ช่วยให้เพิ่ม `v2` ในอนาคตได้โดยไม่กระทบของเดิม — นี่คือหัวใจของคำว่า **scalable structure**

สร้างไฟล์เริ่มต้นด้วยคำสั่ง (Windows ใช้ `type nul >` หรือสร้างผ่าน VS Code ก็ได้):

```bash
# สร้างโฟลเดอร์และไฟล์ __init__.py ให้ครบ
mkdir -p app/api/v1/endpoints app/core app/db app/models app/schemas app/services
touch app/__init__.py app/api/__init__.py app/api/v1/__init__.py \
      app/api/v1/endpoints/__init__.py app/core/__init__.py \
      app/db/__init__.py app/models/__init__.py app/schemas/__init__.py \
      app/services/__init__.py
```

### 2.4 สร้างแอปพลิเคชันแรกและรันเซิร์ฟเวอร์

เริ่มจาก `app/main.py` แบบเบื้องต้นก่อน (เดี๋ยว Module 5 จะเพิ่ม router จริง):

```python
# app/main.py
from fastapi import FastAPI
from scalar_fastapi import get_scalar_api_reference

# ปิดหน้าเอกสารเริ่มต้น (Swagger UI ที่ /docs และ ReDoc ที่ /redoc) เพื่อใช้ Scalar แทน
app = FastAPI(
    title="Inventory API",
    version="0.1.0",
    docs_url=None,
    redoc_url=None,
)


@app.get("/health")
async def health_check():
    return {"status": "ok"}


# เปิดหน้าเอกสารด้วย Scalar ที่ /scalar
@app.get("/scalar", include_in_schema=False)
def scalar_docs():
    return get_scalar_api_reference(
        openapi_url=app.openapi_url,
        title=app.title,
    )
```

รันเซิร์ฟเวอร์ด้วย Uvicorn ผ่าน UV (สังเกตว่าใช้ `app.main:app` เพราะ main อยู่ในแพ็คเกจ `app`):

```bash
uv run uvicorn app.main:app --reload
```

ผลลัพธ์ที่คาดหวัง:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Application startup complete.
```

### 2.5 เอกสาร API อัตโนมัติด้วย Scalar

FastAPI สร้าง **OpenAPI Schema** ให้อัตโนมัติจากโค้ด เราเลือกใช้ **Scalar** เป็นหน้าแสดงเอกสาร (แทน Swagger UI เดิม) เพราะหน้าตาทันสมัย ค้นหาเร็ว และมี API Client ในตัวสำหรับทดลองยิง API

| URL | เครื่องมือ | ลักษณะเด่น |
|-----|-----------|-----------|
| `http://127.0.0.1:8000/scalar` | **Scalar** | หน้าเอกสารยุคใหม่ + API Client ทดลองยิง API ได้ในตัว |
| `http://127.0.0.1:8000/openapi.json` | **OpenAPI Schema** | ไฟล์มาตรฐานที่ Scalar และเครื่องมือภายนอกอ่านไปแสดงผล |

> ✅ **ลองทำตาม:** เปิด `http://127.0.0.1:8000/scalar` เลือก endpoint `/health` กดปุ่ม `Test Request` (หรือ `Send`) จะเห็นว่ายิง API ทดสอบได้ทันทีจากเบราว์เซอร์โดยไม่ต้องใช้ Postman

---

## 📚 Module 3: พื้นฐานการสร้าง API ด้วย FastAPI

### เวลา 11:00–12:00 น.

> ใน Module นี้เราเรียนหลักการพื้นฐานก่อนผ่านตัวอย่างสั้น ๆ แล้วใน Module 5 จะนำไปจัดวางในโครงสร้าง `app/api/v1/endpoints/` จริง

---

### 3.1 Path Operations และ Routing

**Path Operation** คือการจับคู่ระหว่าง URL path + HTTP method กับฟังก์ชันที่จะทำงาน FastAPI ใช้ decorator เช่น `@router.get(...)`, `@router.post(...)`

```python
from fastapi import APIRouter

router = APIRouter(prefix="/products", tags=["products"])

# จำลองข้อมูลสินค้าในหน่วยความจำก่อน (Module 5 จะเปลี่ยนเป็นฐานข้อมูลจริง)
products = [
    {"id": 1, "name": "คีย์บอร์ด", "price": 990, "stock": 25},
    {"id": 2, "name": "เมาส์", "price": 590, "stock": 40},
]


@router.get("")        # อ่านสินค้าทั้งหมด → GET /products
async def list_products():
    return products
```

### 3.2 Path Parameters และ Query Parameters

**Path Parameter** คือค่าที่ฝังอยู่ใน URL (มักใช้ระบุ resource เฉพาะตัว) ส่วน **Query Parameter** คือค่าที่ส่งต่อท้าย URL หลังเครื่องหมาย `?` (มักใช้กรอง/แบ่งหน้า)

```python
from fastapi import APIRouter, HTTPException

router = APIRouter(prefix="/products", tags=["products"])


# Path Parameter: /products/1 → product_id = 1 (FastAPI แปลงเป็น int ให้)
@router.get("/{product_id}")
async def get_product(product_id: int):
    for product in products:
        if product["id"] == product_id:
            return product
    raise HTTPException(status_code=404, detail="ไม่พบสินค้า")


# Query Parameter: /products/search?keyword=เมาส์&limit=10
@router.get("/search/")
async def search_products(keyword: str = "", limit: int = 10):
    result = [p for p in products if keyword in p["name"]]
    return result[:limit]
```

| รูปแบบ | ตัวอย่าง URL | เหมาะกับ |
|--------|--------------|----------|
| Path Parameter | `/products/5` | ระบุทรัพยากรเฉพาะตัว (id) |
| Query Parameter | `/products?limit=10&skip=0` | กรอง, เรียงลำดับ, แบ่งหน้า (pagination) |

### 3.3 รับข้อมูลผ่าน Request Body ด้วย Pydantic

สำหรับ `POST`/`PUT` ที่ต้องส่งข้อมูลเข้ามา เราใช้ **Pydantic Model** กำหนดโครงสร้างข้อมูล FastAPI จะตรวจสอบความถูกต้อง (validate) และแปลงชนิดข้อมูลให้อัตโนมัติ

```python
from pydantic import BaseModel


# Pydantic Model: กำหนดรูปร่างของข้อมูลที่รับเข้ามา
class ProductCreate(BaseModel):
    name: str
    price: float
    stock: int = 0          # ค่าเริ่มต้น = 0


@router.post("", status_code=201)
async def create_product(product: ProductCreate):
    new_product = {"id": len(products) + 1, **product.model_dump()}
    products.append(new_product)
    return new_product
```

> 💡 **สิ่งที่ FastAPI ทำให้อัตโนมัติ:** ถ้าส่ง `price` มาเป็นข้อความที่แปลงเป็นตัวเลขไม่ได้ FastAPI จะตอบกลับ `422 Unprocessable Entity` พร้อมบอกว่าฟิลด์ไหนผิด โดยที่เราไม่ต้องเขียนโค้ดตรวจสอบเอง

### 3.4 ตรวจสอบความถูกต้องของข้อมูลด้วย Pydantic

Pydantic v2 ใช้ `Field` กำหนดกฎเพิ่มเติม เช่น ค่าต่ำสุด-สูงสุด ความยาวข้อความ:

```python
from pydantic import BaseModel, Field


class ProductCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    price: float = Field(gt=0, description="ราคาต้องมากกว่า 0")
    stock: int = Field(ge=0, default=0)        # ge = greater or equal (>= 0)
```

| ตัวกำหนด (Field) | ความหมาย | ตัวอย่าง |
|------------------|----------|----------|
| `gt` / `ge` | มากกว่า / มากกว่าหรือเท่ากับ | `Field(gt=0)` |
| `lt` / `le` | น้อยกว่า / น้อยกว่าหรือเท่ากับ | `Field(le=100)` |
| `min_length` / `max_length` | ความยาวข้อความต่ำสุด/สูงสุด | `Field(max_length=100)` |
| `default` | ค่าเริ่มต้นเมื่อไม่ส่งมา | `Field(default=0)` |

### 3.5 จัดกลุ่ม Endpoint ด้วย APIRouter และ API Versioning

เราใช้ **APIRouter** แยกกลุ่ม endpoint ตามทรัพยากร (วางในไฟล์ `endpoints/`) แล้วรวมเข้าด้วยกันที่ `api/v1/api.py` ก่อนนำไป mount ใน `main.py` พร้อม prefix `/api/v1`

```python
# app/api/v1/api.py — รวม router ทั้งหมดของ v1
from fastapi import APIRouter
from app.api.v1.endpoints import products

api_router = APIRouter()
api_router.include_router(products.router)
```

```python
# app/main.py — mount router v1 ด้วย prefix /api/v1
from fastapi import FastAPI
from app.api.v1.api import api_router

app = FastAPI(title="Inventory API")
app.include_router(api_router, prefix="/api/v1")
```

> ✅ **ผลลัพธ์:** endpoint `list_products` จะอยู่ที่ `GET /api/v1/products` และถูกจัดกลุ่มไว้ใต้ tag `products` ในหน้า Scalar การมี prefix `/api/v1` ทำให้เพิ่ม `v2` ในอนาคตได้โดยไม่กระทบ client เดิม

---

## 📚 Module 4: การจัดการ Request, Response และข้อผิดพลาด

### เวลา 13:00–13:45 น.

---

### 4.1 กำหนด Response Model และ Status Code

เราควรแยก **Schema สำหรับรับเข้า** (input) ออกจาก **Schema สำหรับส่งออก** (output) เพราะบางฟิลด์ไม่ควรเปิดเผย (เช่น password) และบางฟิลด์มีเฉพาะตอนตอบกลับ (เช่น `id`)

```python
from pydantic import BaseModel


class ProductCreate(BaseModel):       # ใช้รับข้อมูลเข้า
    name: str
    price: float
    stock: int = 0


class ProductResponse(BaseModel):     # ใช้ตอบกลับ
    id: int
    name: str
    price: float
    stock: int


# response_model บอก FastAPI ว่าจะกรอง/จัดรูปข้อมูลตอบกลับตามนี้
@router.post("", response_model=ProductResponse, status_code=201)
async def create_product(product: ProductCreate):
    new_product = {"id": 1, **product.model_dump()}
    return new_product
```

| สถานการณ์ | Status Code ที่เหมาะสม |
|-----------|------------------------|
| สร้างข้อมูลใหม่สำเร็จ (POST) | `201 Created` |
| อ่าน/แก้ไขสำเร็จ (GET/PUT) | `200 OK` |
| ลบสำเร็จ ไม่มีข้อมูลตอบกลับ | `204 No Content` |
| ข้อมูลที่ส่งมาไม่ถูกต้อง | `422 Unprocessable Entity` |
| ไม่พบทรัพยากร | `404 Not Found` |

### 4.2 การจัดการข้อผิดพลาดด้วย HTTPException

เมื่อเกิดเหตุการณ์ที่ต้องหยุดและแจ้ง client (เช่น หาข้อมูลไม่เจอ) เราใช้ `HTTPException` กำหนด status code และข้อความได้

```python
from fastapi import APIRouter, HTTPException

router = APIRouter(prefix="/products", tags=["products"])


@router.get("/{product_id}", response_model=ProductResponse)
async def get_product(product_id: int):
    product = find_product(product_id)
    if product is None:
        raise HTTPException(
            status_code=404,
            detail=f"ไม่พบสินค้ารหัส {product_id}",
        )
    return product
```

### 4.3 Custom Exception Handler

ถ้าต้องการจัดการ error แบบรวมศูนย์ (เช่น เปลี่ยนรูปแบบ JSON ของ error ทั้งระบบ) ใช้ `@app.exception_handler(...)`

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()


class OutOfStockError(Exception):
    def __init__(self, product_name: str):
        self.product_name = product_name


@app.exception_handler(OutOfStockError)
async def out_of_stock_handler(request: Request, exc: OutOfStockError):
    return JSONResponse(
        status_code=409,
        content={"error": f"สินค้า '{exc.product_name}' หมดสต็อก"},
    )
```

### 4.4 Dependency Injection เบื้องต้น

**Dependency Injection (DI)** คือกลไกที่ให้ FastAPI "ฉีด" สิ่งที่ endpoint ต้องใช้เข้ามาให้ (เช่น Database Session, การตรวจสิทธิ์) ช่วยลดโค้ดซ้ำและทดสอบง่ายขึ้น เราใช้ฟังก์ชัน `Depends(...)`

```python
from fastapi import Depends


# dependency: ฟังก์ชันที่จัดเตรียมพารามิเตอร์ค้นหาแบบแบ่งหน้า
def pagination_params(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}


@router.get("")
async def list_products(page: dict = Depends(pagination_params)):
    return {"skip": page["skip"], "limit": page["limit"]}
```

> 💡 **ทำไม DI สำคัญ:** ใน Module 5 เราจะใช้ `Depends(get_db)` ฉีด **Async Database Session** เข้า endpoint ทุกตัว และวันพรุ่งนี้จะใช้ฉีด "ผู้ใช้ที่ล็อกอินอยู่" เพื่อป้องกัน API ด้วย JWT — DI จึงเป็นพื้นฐานสำคัญที่จะใช้ตลอดหลักสูตร

---

## 📚 Module 5: โครงสร้าง Scalable + Async SQLAlchemy (เชื่อมต่อ PostgreSQL)

### เวลา 13:45–15:00 น.

> 💡 **หัวใจของ Module นี้:** เลิกใช้ข้อมูลจำลอง แล้วต่อ FastAPI เข้ากับ PostgreSQL จริงด้วย **Async SQLAlchemy 2.0 + asyncpg** จัดวางตามโครงสร้าง `app/` แบบ layered แล้วทำ Workshop CRUD ครบวงจร

---

### 5.1 ติดตั้งและตั้งค่า PostgreSQL

รัน PostgreSQL ผ่าน Docker เพื่อความสะดวก (ไม่ต้องติดตั้งลงเครื่องตรง ๆ):

```bash
# รัน PostgreSQL 16 ผ่าน Docker
docker run --name inventory-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=inventory \
  -p 5432:5432 \
  -d postgres:16
```

### 5.2 ตั้งค่าระบบด้วย core/config.py (Pydantic Settings)

อย่า hardcode ค่าลับไว้ในโค้ด ให้อ่านจาก Environment Variables ผ่าน **Pydantic Settings**

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    api_v1_prefix: str = "/api/v1"

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

```bash
# .env (ใส่ใน .gitignore — ห้าม commit ขึ้น git)
# สังเกต driver เป็น postgresql+asyncpg สำหรับ Async SQLAlchemy
DATABASE_URL=postgresql+asyncpg://admin:secret@localhost:5432/inventory
```

### 5.3 สร้าง Async Engine และ Session (db/session.py)

หัวใจของการต่อฐานข้อมูลแบบ async อยู่ที่ `create_async_engine` และ `async_sessionmaker`

```python
# app/db/session.py
from collections.abc import AsyncGenerator

from sqlalchemy.ext.asyncio import (
    create_async_engine,
    async_sessionmaker,
    AsyncSession,
)

from app.core.config import settings

# Async Engine — ใช้ driver asyncpg
engine = create_async_engine(settings.database_url, echo=True)

# โรงงานสร้าง AsyncSession (expire_on_commit=False เพื่อใช้ object ต่อหลัง commit ได้)
AsyncSessionLocal = async_sessionmaker(bind=engine, expire_on_commit=False)


# dependency สำหรับฉีด AsyncSession เข้า endpoint แล้วปิดให้อัตโนมัติ
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session
```

> ⚠️ **เรื่อง Async Session:** หนึ่งคำขอ (request) ใช้หนึ่ง Session แล้วปิดเมื่อจบ การใช้ `async with` ใน dependency `get_db` ทำให้ session ถูกปิดให้อัตโนมัติทุกครั้งหลังตอบกลับ ไม่ว่าจะสำเร็จหรือเกิด error และทุกการคุยกับฐานข้อมูลต้องใช้ `await`

### 5.4 สร้าง Base Class และ Model (models/)

แยก Base class ออกมาเป็น `base_class.py` แล้วให้ทุก Model สืบทอด — ตรงตามแนวทางโปรเจกต์ตัวอย่าง

```python
# app/models/base_class.py
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass
```

```python
# app/models/product.py
from sqlalchemy.orm import Mapped, mapped_column
from app.models.base_class import Base


class Product(Base):
    __tablename__ = "products"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(index=True)
    price: Mapped[float]
    stock: Mapped[int] = mapped_column(default=0)
```

### 5.5 แยก Pydantic Schema ออกจาก Database Model (schemas/)

ข้อควรระวังสำคัญ: **Database Model (SQLAlchemy)** กับ **Schema (Pydantic)** เป็นคนละสิ่ง ควรแยกชัดเจน

```
┌─────────────────────────┐         ┌──────────────────────────┐
│  Pydantic Schema         │         │  SQLAlchemy Model         │
│  (app/schemas/)          │         │  (app/models/)            │
│  - ตรวจ/แปลงข้อมูล I/O    │  ←→     │  - ผูกกับตารางในฐานข้อมูล  │
│  - ใช้คุยกับ "โลกภายนอก"  │         │  - ใช้คุยกับ "ฐานข้อมูล"   │
└─────────────────────────┘         └──────────────────────────┘
```

```python
# app/schemas/product.py
from pydantic import BaseModel, Field, ConfigDict


class ProductCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    price: float = Field(gt=0)
    stock: int = Field(ge=0, default=0)


class ProductResponse(BaseModel):
    id: int
    name: str
    price: float
    stock: int

    # อนุญาตให้สร้าง schema นี้จาก ORM object ได้โดยตรง
    model_config = ConfigDict(from_attributes=True)
```

### 5.6 รวม Model ให้ Alembic เห็น (db/base.py)

```python
# app/db/base.py — import ทุก Model มารวมไว้ที่เดียว เพื่อให้ Alembic มองเห็นตาราง
from app.models.base_class import Base  # noqa: F401
from app.models.product import Product  # noqa: F401
```

### 5.7 ชั้น Service (services/) — Business Logic ที่ทำงานกับ DB

ตามแนวทางโปรเจกต์ตัวอย่าง logic การคุยกับฐานข้อมูลจะอยู่ในชั้น **Service** ไม่ปนกับ endpoint

```python
# app/services/product_service.py
from fastapi import HTTPException
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.product import Product
from app.schemas.product import ProductCreate


class ProductService:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def list(self, skip: int = 0, limit: int = 10) -> list[Product]:
        result = await self.db.execute(select(Product).offset(skip).limit(limit))
        return list(result.scalars().all())

    async def get(self, product_id: int) -> Product:
        product = await self.db.get(Product, product_id)
        if product is None:
            raise HTTPException(status_code=404, detail="ไม่พบสินค้า")
        return product

    async def create(self, payload: ProductCreate) -> Product:
        product = Product(**payload.model_dump())
        self.db.add(product)
        await self.db.commit()
        await self.db.refresh(product)
        return product

    async def update(self, product_id: int, payload: ProductCreate) -> Product:
        product = await self.get(product_id)
        for key, value in payload.model_dump().items():
            setattr(product, key, value)
        await self.db.commit()
        await self.db.refresh(product)
        return product

    async def delete(self, product_id: int) -> None:
        product = await self.get(product_id)
        await self.db.delete(product)
        await self.db.commit()
```

### 5.8 Workshop 5 — สร้าง RESTful CRUD API (Async) เชื่อมต่อ PostgreSQL

> **โจทย์:** สร้าง endpoint สินค้าให้ครบ 4 การกระทำ (Create, Read, Update, Delete) โดยให้ชั้น endpoint เรียกใช้ `ProductService` และเก็บข้อมูลจริงใน PostgreSQL

```python
# app/api/v1/endpoints/products.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.schemas.product import ProductCreate, ProductResponse
from app.services.product_service import ProductService

router = APIRouter(prefix="/products", tags=["products"])


# CREATE
@router.post("", response_model=ProductResponse, status_code=201)
async def create_product(payload: ProductCreate, db: AsyncSession = Depends(get_db)):
    return await ProductService(db).create(payload)


# READ (ทั้งหมด) — รองรับ pagination
@router.get("", response_model=list[ProductResponse])
async def list_products(skip: int = 0, limit: int = 10, db: AsyncSession = Depends(get_db)):
    return await ProductService(db).list(skip, limit)


# READ (รายตัว)
@router.get("/{product_id}", response_model=ProductResponse)
async def get_product(product_id: int, db: AsyncSession = Depends(get_db)):
    return await ProductService(db).get(product_id)


# UPDATE
@router.put("/{product_id}", response_model=ProductResponse)
async def update_product(product_id: int, payload: ProductCreate, db: AsyncSession = Depends(get_db)):
    return await ProductService(db).update(product_id, payload)


# DELETE
@router.delete("/{product_id}", status_code=204)
async def delete_product(product_id: int, db: AsyncSession = Depends(get_db)):
    await ProductService(db).delete(product_id)
```

ประกอบทุกอย่างเข้าด้วยกันที่ `main.py`:

```python
# app/main.py
from fastapi import FastAPI
from scalar_fastapi import get_scalar_api_reference

from app.core.config import settings
from app.api.v1.api import api_router

app = FastAPI(
    title="Inventory API",
    version="0.1.0",
    docs_url=None,
    redoc_url=None,
)
app.include_router(api_router, prefix=settings.api_v1_prefix)


@app.get("/health")
async def health_check():
    return {"status": "ok"}


@app.get("/scalar", include_in_schema=False)
def scalar_docs():
    return get_scalar_api_reference(openapi_url=app.openapi_url, title=app.title)
```

ทดสอบผ่านหน้า Scalar ที่ `/scalar` โดยลองสร้างสินค้า → ดึงรายการ → แก้ไข → ลบ ตามลำดับ

| Method | Endpoint | การทำงาน | Status สำเร็จ |
|--------|----------|----------|---------------|
| POST | `/api/v1/products` | สร้างสินค้าใหม่ | 201 |
| GET | `/api/v1/products` | ดึงรายการสินค้า (แบ่งหน้า) | 200 |
| GET | `/api/v1/products/{id}` | ดึงสินค้ารายตัว | 200 |
| PUT | `/api/v1/products/{id}` | แก้ไขสินค้า | 200 |
| DELETE | `/api/v1/products/{id}` | ลบสินค้า | 204 |

---

## 📚 Module 6: Migration ด้วย Alembic และความสัมพันธ์ของข้อมูล

### เวลา 15:00–16:00 น.

---

### 6.1 ทำไมต้องใช้ Database Migration

เมื่อโครงสร้างฐานข้อมูลเปลี่ยน (เพิ่มคอลัมน์, แก้ชนิดข้อมูล) เราต้องการระบบบันทึก "การเปลี่ยนแปลงทีละขั้น" ที่ย้อนกลับได้และทำซ้ำได้บนทุกเครื่อง เราใช้ **Alembic** ซึ่งเป็นเครื่องมือคู่กับ SQLAlchemy เนื่องจากโปรเจกต์เราเป็น async จึงใช้เทมเพลตแบบ async

```bash
# เริ่มต้น Alembic ด้วยเทมเพลต async (สร้างโฟลเดอร์ alembic/ + alembic.ini)
uv run alembic init -t async alembic
```

### 6.2 ตั้งค่าและสร้าง Migration แรก

แก้ `alembic/env.py` ให้ชี้ metadata ของ Model และดึง URL จาก settings:

```python
# alembic/env.py (ส่วนที่แก้)
from app.core.config import settings
from app.db.base import Base   # import เพื่อให้ Alembic เห็นทุกตาราง

# ตั้งค่า URL จาก .env ของเรา
config.set_main_option("sqlalchemy.url", settings.database_url)

target_metadata = Base.metadata
```

สร้างและรัน migration:

```bash
# สร้างไฟล์ migration อัตโนมัติจากการเปลี่ยนแปลงของ Model
uv run alembic revision --autogenerate -m "create products table"

# นำ migration ไปใช้กับฐานข้อมูลจริง
uv run alembic upgrade head
```

| คำสั่ง Alembic | ความหมาย |
|----------------|----------|
| `alembic revision --autogenerate -m "..."` | สร้างไฟล์ migration จากความต่างของ Model |
| `alembic upgrade head` | อัปเดตฐานข้อมูลไปเวอร์ชันล่าสุด |
| `alembic downgrade -1` | ย้อนกลับ 1 เวอร์ชัน |
| `alembic history` | ดูประวัติ migration ทั้งหมด |

> 💡 **ข้อดีของ async template:** `alembic init -t async` จะสร้าง `env.py` ที่รองรับ `asyncpg` ให้แล้ว เราจึงใช้ `DATABASE_URL` ตัวเดียวกับแอปได้เลย ไม่ต้องสลับ driver

### 6.3 ออกแบบความสัมพันธ์ของข้อมูล (One-to-Many)

ระบบคลังสินค้าจริงต้องมี **หมวดหมู่ (Category)** ด้วย โดย 1 หมวดหมู่มีได้หลายสินค้า แต่ 1 สินค้าอยู่ได้ 1 หมวดหมู่ — นี่คือความสัมพันธ์ **One-to-Many**

```
   Category (หมวดหมู่)                Product (สินค้า)
   ┌──────────────┐   1        N    ┌────────────────────┐
   │ id           │ ───────────────►│ id                 │
   │ name         │                 │ name               │
   └──────────────┘                 │ category_id (FK)   │
                                     └────────────────────┘
```

```python
# app/models/category.py
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.models.base_class import Base


class Category(Base):
    __tablename__ = "categories"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)

    # หนึ่งหมวดหมู่มีหลายสินค้า
    products: Mapped[list["Product"]] = relationship(back_populates="category")
```

```python
# app/models/product.py (เพิ่มความสัมพันธ์)
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.models.base_class import Base


class Product(Base):
    __tablename__ = "products"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(index=True)
    price: Mapped[float]
    stock: Mapped[int] = mapped_column(default=0)

    # สินค้าหนึ่งตัวอยู่หนึ่งหมวดหมู่
    category_id: Mapped[int | None] = mapped_column(ForeignKey("categories.id"))
    category: Mapped["Category | None"] = relationship(back_populates="products")
```

> ⚠️ **อย่าลืม:** เพิ่ม `from app.models.category import Category` ใน `app/db/base.py` ด้วย เพื่อให้ Alembic มองเห็นตารางใหม่ แล้วรัน `alembic revision --autogenerate` + `alembic upgrade head` อีกครั้ง

### 6.4 Many-to-Many และ Association Table

ในกรณีที่สินค้าหนึ่งตัวมีได้หลายป้ายกำกับ (Tag) และป้ายหนึ่งใช้กับหลายสินค้าได้ ก็เป็นความสัมพันธ์ **Many-to-Many** ซึ่งต้องมีตารางกลาง (Association Table)

```python
# app/models/tag.py
from sqlalchemy import Table, Column, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.models.base_class import Base

# ตารางกลางเชื่อม products กับ tags
product_tags = Table(
    "product_tags",
    Base.metadata,
    Column("product_id", ForeignKey("products.id"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id"), primary_key=True),
)


class Tag(Base):
    __tablename__ = "tags"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    products: Mapped[list["Product"]] = relationship(
        secondary=product_tags, back_populates="tags"
    )
```

| ความสัมพันธ์ | ตัวอย่าง | วิธีในฐานข้อมูล |
|--------------|----------|-----------------|
| One-to-Many | Category → Products | Foreign Key ฝั่ง "หลาย" |
| Many-to-Many | Products ↔ Tags | Association Table (ตารางกลาง) |

### 6.5 Query ข้อมูลที่มีความสัมพันธ์ (เลี่ยงปัญหา N+1)

ใน async SQLAlchemy การโหลดความสัมพันธ์แบบ lazy จะใช้ไม่ได้ตรง ๆ จึงต้องใช้ **eager loading** เช่น `selectinload` เสมอ

```python
# ภายใน ProductService
from sqlalchemy import select
from sqlalchemy.orm import selectinload


async def list_with_category(self, skip: int = 0, limit: int = 10):
    stmt = (
        select(Product)
        .options(selectinload(Product.category))   # โหลดหมวดหมู่มาด้วยใน query เดียว
        .offset(skip)
        .limit(limit)
    )
    result = await self.db.execute(stmt)
    return list(result.scalars().all())
```

> ⚠️ **ปัญหา N+1 Query:** ถ้าดึงสินค้า 100 ตัวแล้ววนเข้าถึง `product.category` ทีละตัว จะเกิด query แยก 100 ครั้ง (ช้ามาก) — ใน async ยิ่งสำคัญเพราะ lazy load จะ error การใช้ `selectinload` ช่วยโหลดความสัมพันธ์มาในคราวเดียว

### 6.6 การจัดการ Session และ Connection Pool

Async Engine ก็มี **Connection Pool** เช่นกัน ปรับค่าได้ตอนสร้าง engine:

```python
# app/db/session.py
engine = create_async_engine(
    settings.database_url,
    pool_size=5,        # จำนวน connection หลักในพูล
    max_overflow=10,    # connection เสริมเมื่อพูลเต็ม
    pool_pre_ping=True, # ตรวจสอบว่า connection ยังใช้ได้ก่อนหยิบมาใช้
)
```

---

## 📁 โครงสร้างไฟล์สรุปวันที่ 1

```
inventory-api/
├── app/
│   ├── __init__.py
│   ├── main.py                 # Entry Point + Scalar + include api_router
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── api.py          # รวม router ของ v1
│   │       └── endpoints/
│   │           ├── __init__.py
│   │           └── products.py # CRUD endpoints (async)
│   ├── core/
│   │   ├── __init__.py
│   │   └── config.py           # Pydantic Settings (.env)
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py             # รวม Model ให้ Alembic เห็น
│   │   └── session.py          # Async Engine + get_db
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base_class.py       # Base (DeclarativeBase)
│   │   ├── product.py
│   │   ├── category.py
│   │   └── tag.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── product.py
│   └── services/
│       ├── __init__.py
│       └── product_service.py  # Business Logic (async)
├── alembic/                    # Migration (async template)
├── alembic.ini
├── .env / .env.example
├── pyproject.toml
└── uv.lock
```

---

## 📝 สรุปประจำวันที่ 1

| หัวข้อ | สิ่งที่ทำได้แล้ว |
|--------|----------------|
| Module 1 — Overview | เข้าใจ Web API, REST, HTTP Methods/Status และ Monolith vs Microservices |
| Module 2 — Setup + โครงสร้าง | สร้าง `inventory-api`, วางโครงสร้าง `app/` แบบ scalable และรันด้วย Scalar |
| Module 3 — FastAPI พื้นฐาน | Path/Query Param, Request Body, Pydantic, APIRouter + **API versioning /api/v1** |
| Module 4 — Request/Response/Error | Response Model, Status Code, HTTPException และ Dependency Injection |
| ★ Module 5 — Async PostgreSQL | core/config, db/session (async), models, schemas, services และ **CRUD API จริง** |
| Module 6 — Migration/Relationship | Alembic (async), One-to-Many, Many-to-Many และเลี่ยงปัญหา N+1 |

### ✅ ตรวจสอบความพร้อมก่อนวันพรุ่งนี้

> ให้แน่ใจว่า:
> - รัน `uv run uvicorn app.main:app --reload` แล้วเปิด `/scalar` ได้
> - ฐานข้อมูล PostgreSQL (Docker container `inventory-db`) รันอยู่ และ `.env` ใช้ driver `postgresql+asyncpg`
> - สร้าง/อ่าน/แก้ไข/ลบ สินค้าผ่านหน้า Scalar ที่ `/api/v1/products` ได้ครบทั้ง 4 การกระทำ
> - รัน `uv run alembic upgrade head` แล้วตารางถูกสร้างในฐานข้อมูลจริง
> - เข้าใจการแบ่งชั้น api → service → model และความต่างของ Model (ตาราง) กับ Schema (รับ-ส่งข้อมูล)

---

**💡 คำคมประจำวัน:**

> "API ที่ดีไม่ใช่ API ที่ทำงานได้อย่างเดียว แต่เป็น API ที่คนอื่นเข้าใจและต่อยอดได้ — โครงสร้างที่แยกชั้นชัดเจนตั้งแต่วันแรก คือของขวัญที่คุณมอบให้ตัวเองในวันที่ระบบโต"

---

*เอกสารจัดทำโดย: อาจารย์สามิตร โกยม | IT Genius Engineering Co., Ltd.*
*หลักสูตร Microservices and Web API with Python (2 วัน) | ปรับปรุงล่าสุด: มิถุนายน 2569 (อ้างอิงโครงสร้าง fastapi-db, Async SQLAlchemy)*
