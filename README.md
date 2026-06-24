# Microservices and Web API with Python

ที่เก็บสื่อการสอนและเอกสารประกอบ **หลักสูตรอบรม Microservices and Web API with Python** จัดอบรมโดย **บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด (IT Genius Engineering Co., Ltd.)**

หลักสูตรนี้ออกแบบมาเพื่อต่อยอดจากหลักสูตร *Python for Programmers* โดยตรง พาผู้เรียนพัฒนา RESTful Web API ระดับใช้งานจริงด้วย **FastAPI** เชื่อมต่อ **PostgreSQL** ผ่าน Async SQLAlchemy และ Alembic ทำระบบยืนยันตัวตนด้วย JWT เขียนชุดทดสอบอัตโนมัติ บรรจุแอปลง Docker และก้าวเข้าสู่แนวคิดสถาปัตยกรรม **Microservices** ผ่านการลงมือปฏิบัติจริง (Workshop) ตลอดทั้งหลักสูตร

โปรเจกต์ตัวอย่างที่ใช้ร้อยเรียงตลอด 2 วันคือระบบจัดการสินค้าและคลัง **Inventory API** (อ้างอิงแนวทางจาก [github.com/iamsamitdev/fastapi-db](https://github.com/iamsamitdev/fastapi-db))

---

## ข้อมูลหลักสูตร

| รายการ | รายละเอียด |
|---|---|
| ระยะเวลา | 12 ชั่วโมง (2 วัน) |
| วันที่อบรม | 25–26 มิถุนายน 2569 เวลา 09:00–16:00 น. |
| รูปแบบ | ออนไลน์ผ่านโปรแกรม Zoom |
| เฟรมเวิร์กหลัก | FastAPI |
| ฐานข้อมูล | PostgreSQL |
| เครื่องมือ | UV, SQLAlchemy (Async), Alembic, JWT/OAuth2, pytest + httpx, Docker & Docker Compose, Traefik |

---

## โครงสร้างหลักสูตร

### วันที่ 1 — พัฒนา Web API ด้วย FastAPI และเชื่อมต่อ PostgreSQL

- **Module 1** ภาพรวม Web API และ Microservices (Monolithic vs Microservices, REST/RESTful)
- **Module 2** เตรียมสภาพแวดล้อมและเริ่มต้น FastAPI ด้วย UV
- **Module 3** พื้นฐานการสร้าง API (Path/Query Parameters, Request Body, Pydantic Model)
- **Module 4** การจัดการ Request, Response และข้อผิดพลาด (Response Model, Status Code, HTTPException)
- **Module 5** โครงสร้างโปรเจกต์แบบ Scalable + Async SQLAlchemy 2.0 + Workshop CRUD
- **Module 6** Database Migration ด้วย Alembic และความสัมพันธ์ของข้อมูล (One-to-Many, Many-to-Many)

### วันที่ 2 — Security, Testing, Containerization และก้าวสู่ Microservices

- **Module 7** ระบบยืนยันตัวตนและความปลอดภัย (Authentication & Security ด้วย OAuth2 + JWT)
- **Module 8** โครงสร้างโปรเจกต์ Scalable และการเขียนโค้ดแบบมืออาชีพ
- **Module 9** การทดสอบ API อัตโนมัติ (Unit & Integration Test แบบ async ด้วย pytest + httpx)
- **Module 10** การบรรจุแอปด้วย Docker + Workshop Docker Compose
- **Module 11** ก้าวสู่สถาปัตยกรรม Microservices + Workshop แยกบริการ + Traefik Gateway
- **Module 12** แนวทางการนำขึ้นใช้งานจริง (Deployment Best Practices) + สรุปหลักสูตร

---

## โครงสร้างที่เก็บ

```
.
├── Notes/                 # โน้ตสรุปเนื้อหารายวัน
│   ├── Day1_Note.md
│   └── Day2_Note.md
├── Outlines/              # เอกสารหลักสูตร (course outline)
│   ├── microservices-and-web-api-with-python-course-outline.md
│   └── microservices-web-api-python-course-outline-design.pdf
└── Presentations/         # สไลด์ประกอบการสอน (PDF)
    ├── Day1-Microservices-and-Web-API-with-Python.pdf
    └── Day2-Microservices-and-Web-API-with-Python.pdf
```

| โฟลเดอร์ | คำอธิบาย |
|---|---|
| `Notes/` | โน้ตสรุปเนื้อหาแบบละเอียดของแต่ละวัน ใช้ทบทวนและประกอบการสอน |
| `Outlines/` | เอกสารหลักสูตร (course outline) ทั้งฉบับ Markdown และฉบับ PDF ที่จัดรูปแบบสวยงาม |
| `Presentations/` | สไลด์นำเสนอประกอบการบรรยายของวันที่ 1 และวันที่ 2 (รูปแบบ PDF) |

> หมายเหตุ: ไฟล์และโฟลเดอร์บางส่วน (เช่น แบบทดสอบก่อนเรียน ตัวอย่างภายใน และไฟล์ฉบับร่าง) ถูกกำหนดไว้ใน `.gitignore` จึงไม่รวมอยู่ในที่เก็บนี้

---

## การนำไปใช้

อ่านเอกสารหลักสูตรฉบับเต็มได้ที่ `Outlines/microservices-and-web-api-with-python-course-outline.md` เพื่อดูวัตถุประสงค์ กลุ่มเป้าหมาย ความรู้พื้นฐานที่ต้องมี และรายละเอียดเนื้อหาแต่ละ Module จากนั้นใช้โน้ตใน `Notes/` ควบคู่กับสไลด์ใน `Presentations/` ในการเรียนหรือการสอน

---

## ติดต่อ

**บริษัท ไอทีจีเนียส เอ็นจิเนียริ่ง จำกัด (IT Genius Engineering Co., Ltd.)**

- โทร: 02-570-8449
- มือถือ: 088-807-9770, 092-841-7931
- Line ID: @itgenius
- เว็บไซต์: [www.itgenius.co.th](https://www.itgenius.co.th)
- อีเมล: contact@itgenius.co.th
