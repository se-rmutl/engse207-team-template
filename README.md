# ENGSE207 · S?-T?? · ชื่อทีม

> repo ของทีมสำหรับ Term Project รายวิชา **ENGSE207 สถาปัตยกรรมซอฟต์แวร์** ภาคการศึกษาที่ 2/2569
> หลังได้รหัสทีม แก้บรรทัดหัวเรื่องเป็นรหัสทีมและชื่อทีม เช่น `# ENGSE207 · S1-T03 · cloudcats` แล้วเติมตารางข้อมูลทีมด้านล่าง

## ข้อมูลทีม

| | |
|---|---|
| รหัสทีม | S?-T?? · ดูจากอีเมลแชร์ไฟล์ "ENGSE207 2/2569 · สถานะทีม S?-Txx" ที่ทุกคนได้รับหลังลงทะเบียน |
| ชื่อทีม | ชื่อภาษาอังกฤษเดียวกับในชื่อ repo |
| ไฟล์สถานะทีม | _วางลิงก์ไฟล์จากอีเมลแชร์ไฟล์_ (กำหนดส่ง คะแนนทีมรายจุดตรวจ เวลาเรียน) |
| แก้ไขคำตอบแบบลงทะเบียน | _วางลิงก์ "แก้ไขคำตอบ" จากหน้าหลังส่งฟอร์ม_ ใช้เมื่อต้องแก้ข้อมูลทีม ไม่ต้องกรอกใหม่ |
| สมาชิก บทบาท และกติกาทีม | [docs/team-charter.md](docs/team-charter.md) |
| Cloud URL (ตั้งแต่ T08) | _ยังไม่มี_ |
| กำหนดส่งของ SEC | <https://se-rmutl.github.io/engse207/deliverables.html> |
| สถานะการส่งของทีม | <https://se-rmutl.github.io/engse207/submissions.html> |

> repo นี้เป็น private ลิงก์ไฟล์สถานะทีมและลิงก์แก้ไขคำตอบเห็นเฉพาะคนในทีมกับอาจารย์ อย่าคัดลอกไปไว้ที่สาธารณะ

---

## เริ่มต้น (ตัวแทนทีมทำครั้งเดียว ก่อน T02)

ขั้นตอนเต็มอยู่ที่ <https://se-rmutl.github.io/engse207/register.html>

1. **ตั้งชื่อ repo** `engse207-2569-s<SEC>-<ชื่อทีม>` ตัวพิมพ์เล็ก เช่น `engse207-2569-s1-cloudcats` เลือก **Private** (ยังไม่ต้องรู้รหัสทีม)
2. **เพิ่มผู้มีสิทธิ์** Settings > Collaborators > Add people เพิ่ม `tkeatkaew` และเพื่อนในทีมทุกคน (เพื่อนต้องกดรับคำเชิญในอีเมล)
3. **กรอกแบบลงทะเบียนทีม** วางลิงก์ของ repo นี้ (คัดลอกจากแถบที่อยู่ของเบราว์เซอร์) แล้วเก็บลิงก์ "แก้ไขคำตอบ" ในหน้าหลังส่ง
4. **เติมตารางข้อมูลทีมด้านบน** รหัสทีมและลิงก์ไฟล์สถานะทีมมากับอีเมลแชร์ไฟล์ภายในไม่กี่นาทีหลังส่งฟอร์ม
5. **Team charter** คัดลอก [`templates/team-charter.md`](templates/team-charter.md) ไปเป็น `docs/team-charter.md` แล้วเติมให้ครบ
6. **ผล T01 รายคน** ทุกคนสร้าง `individual/T01-<รหัสนักศึกษา>.md` ของตัวเองตาม [`templates/T01-result.md`](templates/T01-result.md) (แบบสำรวจเครื่อง แบบวัดพื้นฐาน และผลตรวจเครื่อง)
7. commit และ push ทั้งหมดเข้า `main`

ภายใน 1 ชั่วโมง หน้าสถานะการส่งจะขึ้นว่าเปิด repo ได้ ถ้าไม่ขึ้น ตรวจว่าเพิ่ม `tkeatkaew` แล้ว และลิงก์ในแบบลงทะเบียนตรงกับ repo นี้ หรือกด "ตรวจทีมนี้ใหม่" ในหน้าสถานะการส่ง

## repo กลาง กับ repo ทีม

| | repo กลาง [`se-rmutl/engse207-taskboard`](https://github.com/se-rmutl/engse207-taskboard) | repo ทีม (repo นี้) |
|---|---|---|
| เป็นของ | ผู้สอน (public · อ่านอย่างเดียว) | ทีม (private) |
| มีอะไร | **starter ของแต่ละครั้งเรียน** และสิ่งที่ผู้สอนสาธิตในห้อง · หนึ่ง branch ต่อหนึ่งครั้ง (`t02` `t03` …) ครั้งที่ 4 และ 5 มีสอง คือจุดเริ่ม (`t04-start` `t05-start`) กับผลของผู้สอน (`t04` `t05`) | โค้ดของทีมทุกสถาปัตยกรรม · เอกสาร ARCH · บันทึกแล็บ · งานเดี่ยว |
| ใช้ทำอะไร | อ่านตัวอย่าง และทดลองเองบนเครื่อง (ไม่ต้องส่ง) | ทำงานกลุ่ม และส่งงานทุกชิ้น |

README ของแต่ละ branch ใน repo กลางบอกว่าครั้งนั้นเปลี่ยนอะไรจากครั้งก่อน ทำอะไรในห้อง และวิธีลอง

**ทดลองเองบนเครื่อง** (ไม่ต้อง sign in ใช้บน iMac ได้)

```bash
git clone https://github.com/se-rmutl/engse207-taskboard.git
cd engse207-taskboard
git switch t03                     # เลือกครั้งที่ต้องการ
docker compose up -d --build
```

แก้หรือทำพังได้ตามสบาย คืนสภาพด้วย `git restore .` · ถ้ารันโฟลเดอร์รุ่นเดียวกันใน repo ทีมอยู่ ให้ `docker compose down` ฝั่งนั้นก่อน (port ชนกัน)

**นำโค้ดเข้า repo ทีม** ทำเฉพาะครั้งที่ใบงานสั่ง ด้วยคำสั่งในใบงานของครั้งนั้น · ห้ามคัดลอกทั้ง repo กลาง เพราะจะทับ README และไฟล์ของทีม

## ระบบ Task Board ของทีม (ARCH-04)

โค้ด v1 อยู่ที่ราก repo รุ่นต่อจากนั้นเก็บ **หนึ่งโฟลเดอร์ต่อหนึ่งสถาปัตยกรรม** เมื่อถึงครั้งที่เปลี่ยนสถาปัตยกรรม ทีมรับ starter จาก repo กลางมาเป็นโฟลเดอร์ใหม่ แล้วทำงานกลุ่มต่อในโฟลเดอร์นั้น
โฟลเดอร์ของครั้งก่อนเก็บไว้ ไม่ทับ ทีมจึงมีโค้ดครบทุกแบบ เปิดเทียบกันหรือรันคู่กันเพื่อวัดผลได้

| โฟลเดอร์ | ครั้ง | สถาปัตยกรรม | starter (branch ใน repo กลาง) |
|---|---|---|---|
| `app/` `db/` ที่ราก repo | T02–T03 | v1 Monolith | `t02` · `t03` |
| `v2-layered/` | T04 | v2 Layered + Modular Monolith · เริ่มจากโค้ด v1 แล้วทีมตัดเป็นสามชั้น | `t04-start` (ผลของผู้สอนอยู่ที่ `t04`) |
| `v3-ntier/` | T05–T07 | v3 N-Tier (web + api + db) · เริ่มจากโค้ด v2 ที่ผู้สอนเตรียมให้ แล้วทีมแยกเป็นสาม tier | `t05-start` (ผลของผู้สอนอยู่ที่ `t05`) · `t07` |
| `v4-cloud/` | T08 · T12–T14 | v4 N-Tier บน Cloud · **ระบบส่งมอบของทีม** | `t08` |
| `v4-data/` | T09 | ทางเลือกข้อมูล PostgreSQL / MongoDB | `t09` |
| `v5-split/` | T10 | v5 แยกบริการ | `t10` |
| `v6-event/` | T11 | v6 Event-Driven | `t11` |

> **SEC2:** `v2-layered/` และ `v3-ntier/` คือโค้ดที่ผู้สอนแยกเสร็จแล้ว (tag `v2-layered` และ branch `t05`) ส่วนงานรอบสองที่ทีมตัดเองอยู่ใน `v2-steps/` และ `v3-steps/`

> โค้ด v1 อยู่ที่ราก repo ตลอดภาคเรียน ไม่ต้องย้ายเข้าโฟลเดอร์ · v1 กับรุ่นอื่นใช้พอร์ตต่างกัน จึงเปิดเทียบกันได้

แต่ละโฟลเดอร์รันแยกกัน และมี `RUN.md` บอก port กับคำสั่งของรุ่นนั้น

```bash
cd v4-cloud                 # โฟลเดอร์ที่ต้องการ
cp .env.example .env        # แล้วแก้ค่าใน .env (ไฟล์นี้ไม่ถูก commit)
docker compose up -d --build
docker compose ps
```

ระบบส่งมอบ (`v4-cloud/` หรือโฟลเดอร์ที่ทีมเลือกใน ADR-002) · ทีมเติมตารางนี้ และต้องเริ่มใหม่จากศูนย์ตามขั้นตอนข้างบนได้ (clean start) ซึ่งเป็นส่วนหนึ่งของ A6

| บริการ | บนเครื่อง (URL / port) | บน Cloud | หมายเหตุ |
|---|---|---|---|
| web | | | |
| api | | | |
| db | | | |

ล้างทั้งหมดเพื่อทดสอบ clean start: `docker compose down -v` (ในโฟลเดอร์นั้น)

**จำงานแต่ละครั้งด้วย tag** (แนะนำ) จบแล็บแล้วติด tag ชื่อครั้งเรียน ย้อนดูหรือเทียบได้ภายหลัง

```bash
git tag t04 && git push origin t04
git diff t03 t04 --stat          # ครั้งนี้ทีมเปลี่ยนอะไรไป
```

### ทีมที่สร้าง repo ไปแล้ว

repo ทีมไม่อัปเดตตามแม่แบบนี้เอง ไม่ต้องสร้าง repo ใหม่ · README ของทีมที่ยังเขียนว่า `frontend/  backend/` เป็นโครงเดิมซึ่งเลิกใช้แล้ว ให้ปรับตารางโฟลเดอร์และวิธีรันตามสองส่วนข้างบน
ถ้าแม่แบบใน `templates/` มีรุ่นใหม่ ดึงเฉพาะไฟล์นั้นมาได้ เช่น

```bash
curl -fsSL https://raw.githubusercontent.com/se-rmutl/engse207-team-template/main/templates/lab-note.md -o templates/lab-note.md
```

SEC3 ทำตามขั้นตอนในหน้าของ SEC3 เป็นหลัก

## ส่งงานอย่างไร

ส่งโดย **push ไฟล์ตาม path ด้านล่างเข้า branch `main`** ระบบตรวจทุกชั่วโมงว่ามีไฟล์ครบหรือยัง แล้วเทียบเวลา commit แรกของไฟล์กับกำหนดส่ง ระบบดูด้วยว่าไฟล์ไม่ว่าง ไม่ใช่แม่แบบที่ยังไม่เติม และบันทึกแล็บมีหัวข้อที่กำหนด แต่ไม่ได้ตรวจว่าตอบถูก อาจารย์ตรวจและให้คะแนนแยก

- ชื่อไฟล์และโฟลเดอร์ต้องตรงทุกตัวอักษร ไฟล์ที่อยู่ใน branch อื่นยังไม่นับจนกว่าจะ merge
- แม่แบบอยู่ใน [`templates/`](templates/) **คัดลอก**ไปไว้ตาม path แล้วแก้ ไม่ต้องแก้ในโฟลเดอร์ templates
- บันทึกแล็บตั้งแต่ T02 ใช้ปุ่ม **คัดลอกบันทึกแล็บ** ในใบงาน หัวข้อจะตรงกับที่ระบบตรวจ
- จุดตรวจที่ใช้ tag ต้อง push tag ขึ้น GitHub ด้วย `git tag t07-a5a && git push origin t07-a5a`

```text
<repo>/
├── README.md                      วิธีรันแบบ clean start และ Cloud URL           D06 · A6
├── app/ · db/ · docker-compose.yml   โค้ด v1 ที่ราก (T02–T03)
├── v2-layered/ … v6-event/        โค้ดของทีม โฟลเดอร์ละสถาปัตยกรรม (ARCH-04)
│                                  แต่ละโฟลเดอร์: docker-compose.yml .env.example RUN.md + app/ หรือ web/ api/ db/
├── v4-cloud/                      ระบบส่งมอบ: docker-compose.yml · .env.example (ไม่มีค่าจริง)   A6
├── docs/
│   ├── team-charter.md            สมาชิก บทบาท กติกาทีม                           D02
│   ├── arch-01-context.md         ARCH-01 บริบท ขอบเขต quality scenarios          D03 · A5a
│   ├── arch-02-diagrams/          ARCH-02 ไฟล์ .drawio ต้นฉบับ และภาพ .png/.svg    D04 · D06 · A5a · A5b
│   ├── arch-03-adr/               ADR-001-<ชื่อเรื่อง>.md · ADR-002-<ชื่อเรื่อง>.md · data-note.md
│   ├── arch-05-evaluation.md      ARCH-05 การประเมินจากหลักฐาน                    D09 · A7
│   ├── arch-06-handover.md        ARCH-06 บทสรุปส่งต่อ ไทย/อังกฤษ                  H06
│   ├── labs/t02.md … t14.md       บันทึกแล็บ ครั้งละไฟล์                            L02–L14
│   │                              SEC2 มี t04-steps.md และ t05-steps.md ด้วย       L04b L05b
│   └── presentation/slides.pdf    สไลด์นำเสนอ T15                                 A8
└── individual/                    งานเดี่ยว ชื่อไฟล์ลงท้ายด้วยรหัสนักศึกษา
    ├── T01-<รหัส>.md              ผล T01 เครื่องและแบบวัดพื้นฐาน                  I01
    ├── LAB0-<รหัส>.md            หลักฐาน Lab 0A และ 0B                          I02
    ├── A1a-<รหัส>.md · A1b-<รหัส>.md   log และ diff ของจุดตรวจรายคน             A1
    ├── A2a-<รหัส>.md · A2b-<รหัส>.md   เหตุผลเลือกแบบ · อ่านผลทดลอง            A2
    ├── A9-log-<รหัส>.md           บันทึกบทบาท แหล่งอ้างอิง การใช้ AI ทุกครั้งสอน    A9
    └── A9-reflection-<รหัส>.md    Reflection ท้ายภาค                               A9
```

รหัสนักศึกษาเขียนเต็มแบบมีขีด เช่น `individual/T01-68543210000-0.md`

| แม่แบบ | คัดลอกไปเป็น |
|---|---|
| [team-charter.md](templates/team-charter.md) | `docs/team-charter.md` |
| [T01-result.md](templates/T01-result.md) | `individual/T01-<รหัส>.md` |
| [lab-note.md](templates/lab-note.md) | `docs/labs/tNN.md` เช่น `docs/labs/t02.md` |
| [arch-01-context.md](templates/arch-01-context.md) | `docs/arch-01-context.md` |
| [arch-02-diagrams.md](templates/arch-02-diagrams.md) | `docs/arch-02-diagrams/README.md` (คู่กับไฟล์ .drawio และภาพ) |
| [adr.md](templates/adr.md) | `docs/arch-03-adr/ADR-001-<ชื่อเรื่อง>.md` · `ADR-002-…` |
| [data-note.md](templates/data-note.md) | `docs/arch-03-adr/data-note.md` |
| [arch-05-evaluation.md](templates/arch-05-evaluation.md) | `docs/arch-05-evaluation.md` |
| [arch-06-handover.md](templates/arch-06-handover.md) | `docs/arch-06-handover.md` |
| [A1-log.md](templates/A1-log.md) | `individual/A1a-<รหัส>.md` · `individual/A1b-<รหัส>.md` |
| [A2a-rationale.md](templates/A2a-rationale.md) | `individual/A2a-<รหัส>.md` |
| [A2b-reading.md](templates/A2b-reading.md) | `individual/A2b-<รหัส>.md` |
| [A9-log.md](templates/A9-log.md) | `individual/A9-log-<รหัส>.md` |
| [A9-reflection.md](templates/A9-reflection.md) | `individual/A9-reflection-<รหัส>.md` |

## กติกา Git ของทีม

- `main` ต้องรันได้เสมอ งานใหม่ทำใน branch แล้วเปิด Pull Request ให้เพื่อนอีกคนรีวิวก่อน merge
- อย่าเปลี่ยนชื่อโฟลเดอร์ `v2-layered/` … `v6-event/` และอย่าย้าย `app/` `db/` ของ v1 ใบงานอ้างตาม path นี้
- งานแต่ละชิ้นผูกกับ issue และมีผู้รับผิดชอบ
- ห้าม commit `.env` หรือ secrets ใช้ `.env.example` แทน
- ไฟล์งานเดี่ยวใน `individual/` เจ้าของไฟล์เป็นคน commit เอง
- ใช้ AI ได้ในแล็บ งานทีม และ A9 โดยระบุว่าใช้ส่วนไหนและตรวจผลก่อนใช้ ไม่ใช้ใน A1 และการสอบ


## ประวัติการปรับแม่แบบ

- 27 ธ.ค. 2569 · T05 เริ่มจาก branch `t05-start` · บอกโฟลเดอร์งานรอบสองของ SEC2 · บันทึกแล็บใช้ปุ่มในใบงาน · เพิ่ม `LAB0-<รหัส>.md` · บอกว่าระบบตรวจอะไรบ้าง
- 26 ธ.ค. 2569 · โค้ด v1 อยู่ที่ราก repo ตลอด (เดิมเขียนว่าจะย้ายเข้า `v1-monolith/`) · T04 เริ่มจาก branch `t04-start`
- 10 ธ.ค. 2569 · โค้ดของทีมเป็นหนึ่งโฟลเดอร์ต่อหนึ่งสถาปัตยกรรม (แทน `frontend/ backend/`) · เพิ่มส่วน "repo กลาง กับ repo ทีม" · บันทึกแล็บมีช่องโฟลเดอร์ที่ใช้และ tag

---

ENGSE207 สถาปัตยกรรมซอฟต์แวร์ · ภาค 2/2569 · มทร.ล้านนา · เว็บรายวิชา <https://se-rmutl.github.io/engse207/>
