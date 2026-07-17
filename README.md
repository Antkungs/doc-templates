# คลังเทมเพลตเอกสาร (Document Templates)

เว็บแสดงเทมเพลตเอกสาร Word ให้ดาวน์โหลด — เปิดใน Word เติมเนื้อหา แล้วกด Ctrl+A → F9 อัปเดตสารบัญ/เลข

## รัน
```bash
cd /Users/thamrong/Project-AiMachine/doc-templates
python3 -m http.server 5176   # เปิด http://localhost:5176
```

## เทมเพลตที่มี
- **Manual_Template.docx** — คู่มือการใช้งาน (ล้อ style ทอง TH Sarabun New) บท 1–8
- **Software_Doc_Template.docx** — เอกสารซอฟต์แวร์ (Tahoma น้ำเงิน)

## เพิ่มเทมเพลตใหม่
วางไฟล์ .docx ใน `templates/` แล้วเพิ่ม `<article class="card">` ใน`index.html`
