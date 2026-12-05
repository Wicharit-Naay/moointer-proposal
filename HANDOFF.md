# HANDOFF — Moo Inter (MSP) Proposal 01 + IDC Company Profile

อัปเดตล่าสุด: 5 ธ.ค. 2569 · เขียนโดย Claude เพื่อส่งต่องาน

## 1) Repository และเว็บ
| งาน | Repo | เว็บจริง (GitHub Pages จาก `main` / root) |
|---|---|---|
| Proposal 01 · หมูอินเตอร์ | `Wicharit-Naay/moointer-proposal` | https://wicharit-naay.github.io/moointer-proposal/ |
| IDC Company Profile | `Wicharit-Naay/idc-company-profile` | https://wicharit-naay.github.io/idc-company-profile/ |

- push ขึ้น `main` = เว็บอัปเดตเองใน 1–2 นาที
- ทุกครั้งที่แก้ CSS/JS ให้เปลี่ยนเลข `?v=` ท้ายลิงก์ไฟล์ใน `index.html` (กันเบราว์เซอร์จำไฟล์เก่า)
- ห้าม commit `.env`, รหัสผ่าน, ข้อมูลลูกค้าจริง หรือรายละเอียดเชิงพาณิชย์จากเอกสารลับ

## 2) โครงสร้างไฟล์ (ทั้งสอง repo เหมือนกัน)
```
index.html            1 <section class="slide"> = 1 สไลด์ (เวที 1920x1080 ย่อ/ขยายอัตโนมัติ)
assets/css/style.css  ดีไซน์ทั้งหมด
assets/js/app.js      ระบบนำเสนอ: ลูกศรเลื่อน, F เต็มจอ, O ภาพรวม, P ปากกา, Z ซูม, #slide-N
assets/js/content.js  (เฉพาะ IDC) ข้อมูลแก้ง่าย: ทีมงาน, 4 แพลตฟอร์ม (ชื่อ/QR/รูปหน้าจอ/ลิงก์), ลิงก์ TALLY
assets/img, assets/media, assets/fonts (Prompt ไทย self-host)
```
แอนิเมชัน: ใส่ class `rv` (+ `l` `r` `z` `f` `dn` `bl`) และ `style="--d:300"` (ms) ให้ element จะเล่นเมื่อเข้าสไลด์

## 3) สถานะ Moo Inter (repo นี้) — 6 สไลด์
1 ปก · 2 ระบบ 01 คืออะไร · 3 มีอะไรบ้าง (เอกสาร 5 ประเภท → Moointer AI LINE → Agent A1–A4 → ผลลัพธ์) · 4 คลิปเต็มจอ "ส่งเอกสารปิดกะผ่าน LINE" (`assets/media/moointer-demo.mp4`, เล่นเองเมื่อเข้าหน้า) · 5 แผน 7 สัปดาห์ + KPI · 6 ก้าวต่อไป 01→02→03 + ขอบคุณ

ข้อตกลง: เว็บนี้เป็นสาธารณะ จึง**ไม่ใส่ข้อมูลราคา ROI หรือเงื่อนไขการชำระเงิน**จากเอกสารต้นฉบับ (เอกสารลับเฉพาะ) — เพิ่มได้เฉพาะเมื่อเจ้าของงานสั่ง

## 4) งานค้าง (ด่วน) — คลิปขั้นตอน 3 บทบาท + เสียงพากย์ (แยกคลิป)
1. สไลด์นำเสนอหมูอินเตอร์: เพิ่มช่วง "การใช้งาน 3 บทบาท" หน้าละ 1 คลิป (ใช้โครงสไลด์ 4 เป็นต้นแบบ)
2. คลิป User: ขั้นตอนตั้งแต่เข้าใช้งานจนส่งงานเสร็จ
3. คลิป Admin: ทุกเมนู + รายละเอียด ลงลึกเรื่องการป้องกันข้อมูล (สิทธิ์ผู้ใช้, แยกข้อมูลรายสาขา, ประวัติการแก้ไข/ตรวจย้อน)
4. คลิปผู้บริหาร: Dashboard ดูยอด เจาะลึก กลุ่ม → ภาค/จังหวัด → สาขา → กะ → เอกสารต้นทาง

ยังรอจากเจ้าของงาน: ลิงก์ระบบ + บัญชีทดสอบ 3 บทบาท (ให้เจ้าของล็อกอินเอง) · ใช้ข้อมูลทดสอบเท่านั้น (ข้อมูลจริงต้องเบลอ) · ความยาวคลิป (เสนอ User ~2 นาที, Admin 4–5 นาที, ผู้บริหาร ~2 นาที)

เสียงพากย์: Claude สร้างเสียงไทยไม่ได้ — แผนคือเขียนบทพากย์ตามช่วงเวลา + ซับไตเติล แล้วนำไฟล์เสียงที่อัด/TTS มารวมด้วย ffmpeg

## 5) คำสั่งที่ใช้บ่อย
บีบคลิปให้เล็กสำหรับเว็บ:
`ffmpeg -i in.mp4 -c:v libx264 -preset veryfast -crf 25 -pix_fmt yuv420p -movflags +faststart -an out.mp4`

รวมเสียงพากย์เข้าคลิป:
`ffmpeg -i clip.mp4 -i voice.m4a -c:v copy -c:a aac -shortest -movflags +faststart out.mp4`

ดูตัวอย่างในเครื่อง (เซิร์ฟเวอร์ต้องรองรับ Range วิดีโอจึงเลื่อนได้) หรือทดสอบผ่าน GitHub Pages

## 6) งาน IDC Company Profile (เสร็จแล้ว, 17 สไลด์)
แก้ข้อมูลที่ `assets/js/content.js`: ผังทีม (TEAM), แพลตฟอร์ม Front-office / TallyBotline / NanoAiBot / TallyApp (qr, shot, shotType, url)
