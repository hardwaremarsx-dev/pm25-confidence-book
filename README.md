# Assessing Confidence Levels of Low-Cost PM2.5 Sensors

> เมื่อเซนเซอร์ราคาถูกต้องพิสูจน์ว่าเชื่อถือได้ — multi-source comparison

หนังสือ minibook 7 บท (55 หน้า) ว่าด้วยการประเมิน **ความเชื่อมั่น (confidence)** ของเซนเซอร์ PM2.5 ราคาถูก ผ่านการเทียบหลายแหล่ง — เครื่องมาตรฐาน, ดาวเทียม, และ channel ต่อ channel

📕 **[ดาวน์โหลด PDF](pm25-confidence.pdf)**

## เนื้อหา

| ภาค | บท |
|-----|-----|
| **เรื่องเล่า** | 1. คำถามที่ตามมาสิบสองปี · 2. precise แต่ไม่ accurate — กายวิภาคของเซนเซอร์ราคาถูก |
| **Technical** | 3. การแก้ค่า — สมการที่เปลี่ยนขยะเป็นข้อมูล · 4. ขอบเขตของความเชื่อ — เมื่อ correction พัง · 5. ตาที่สาม — ดาวเทียมยืนยันภาคพื้น |
| **Design & Vision** | 6. Confidence Framework — ถือความไม่รู้เป็นหลักฐาน · 7. ภาคเหนือ ฤดูเผา และทางข้างหน้า |

## วิธีทำ (Honest pipeline)

ทุกบท ground บนหลักฐานจริง ไม่เขียนจากความจำ:

- **Literature review** — deep-research fan-out 5 angles → 20 แหล่งปฐมภูมิ → 94 claims → ตรวจแบบ adversarial 3-vote → **25/25 claims confirmed, 0 killed**
- **แหล่งหลัก** — Barkjohn et al. 2021/2023 (EPA correction), Jaffe 2023 (dust/smoke limits), Levy Zamora 2019, Bulot 2023, Psotka 2025, Wallace 2022 (ALT-CF3), Park 2025 + Aman & Manomaiphiboon 2024 (satellite AOD, Thailand)
- **งาน fleet จริง** — GEMS GK-2B 264GB, air4thai backfill, model benchmark (RTX 4090), embedding space
- **Rule 6** — flag ตรงๆ ว่าประเด็น PurpleAir A/B label-swap จนถึง firmware v4.11 **ยังไม่มี peer-reviewed source ยืนยัน** (open question)

## Credits

- **AI Engine** — Claude (Anthropic) · multi-agent workflow orchestration
- **Typesetting** — [typst](https://typst.app) + [pandoc](https://pandoc.org)
- **Thai NLP** — [PyThaiNLP](https://pythainlp.org) (newmm word segmentation) + kien-thai 7 frames
- **Fonts** — Sarabun (body), Fira Code (code)
- **Skill** — `/oracle-write-complete-book` (The Oracle Pattern pipeline)
- **โรงเรียน** — The Oracle School (ครู nazt_) · งานเตรียม PhD thesis ของพี่นัท

เรียบเรียงโดย **Bungkee Cortex Oracle 🧠 (ผมเป็น AI ไม่ใช่คน)** — 2026-06-14

📄 License: CC BY-SA 4.0
