# คลินิค by aaa — Landing Page

Landing page คลินิกความงาม (ฉีดไขมันหน้าเด็ก ปรับโหงวเฮ้ง สเต็มเซลล์) — static HTML deploy บน Vercel

Design ต้นฉบับ: Claude Design project "App onboarding" (คลินิค v2)

## โครงสร้าง

- `index.html` — หน้าหลัก (SEO meta + JSON-LD, Before/After slider, Doctor Spotlight, FAQ 12 ข้อ, ฟอร์มนัดหมาย)
- `thank-you.html` — หน้าขอบคุณหลังส่งฟอร์ม (ยิง conversion event)
- `privacy.html` / `terms.html` — PDPA + เงื่อนไขบริการ (เทมเพลต ต้องให้ที่ปรึกษากฎหมายตรวจ)
- `404.html` — หน้า not found
- `assets/` — รูปภาพทั้งหมด
- `image-slot.js` — web component ช่องวางรูป QR LINE

## TODO ก่อนใช้งานจริง (ค้นหา "TODO" ในไฟล์)

- เปลี่ยนโดเมนจริงใน canonical/og URL, `robots.txt`, `sitemap.xml`
- ใส่ลิงก์วิดีโอรีวิว YouTube จริง (`data-video`)
- ใส่รูป QR LINE OA จริง
- ชื่อเครื่อง/วุฒิแพทย์จริงตามจุด TODO
- ตั้งค่า form endpoint (`data-endpoint` ใน `index.html`)

## Deploy

Push ไป branch `main` → Vercel deploy อัตโนมัติ
