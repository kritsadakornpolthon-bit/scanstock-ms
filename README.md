# ScanStock คลังใหม่

หน้าเว็บสแกนเบิก / รับเข้า / ปรับยอด สำหรับคลังที่ใช้ลิงก์ใหม่ (เช่น BN) ของ Konoike Asia (Thailand)

- เปิดใช้งาน: `https://kritsadakornpolthon-bit.github.io/scanstock-ms/?storer=รหัสคลัง`
- ข้อมูลอยู่ในไฟล์ Google Sheets "Stock" แท็บ STOCK_MS / TRANSACTION_MS ผ่าน Apps Script
- URL ของ Apps Script ตั้งไว้ใน `config.js`
- เพิ่มคลังใหม่ได้ที่แท็บ STORER (ระบบ = ใหม่, สถานะ = Active)
