# 06 — C4 Container

life-learning-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Learning) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `bdbce12b3f` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project life-learning-api (Docker image เดียว)"]
    API["learning-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["learning-mcp: stdio"]
    DBT["learning-db: migrate, provision"]
  end
  DB[("Neon Postgres: 2 ตารางข้อมูล, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role learning_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role learning_migrator| DB
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `learning-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `learning-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `learning.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `learning-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| challenge | `/v1/challenges` | `learning_challenges` | ไม่ |
| challenge-assignment | `/v1/challenge-assignments` | `learning_challenge_assignments` | ไม่ |

ความสัมพันธ์ในฐานข้อมูลเดียวกัน (foreign key):

```mermaid
erDiagram
  challenge ||--o{ challenge_assignment : "challenge_id"
```

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`
