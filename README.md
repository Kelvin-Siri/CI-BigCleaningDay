# Big Cleaning Day (Supabase + GitHub Pages)

## 1) ตั้งค่า Supabase
1. เปิด Supabase > โปรเจกต์ของคุณ > SQL Editor > New query
2. เปิดไฟล์ `supabase.sql` แก้ข้อความ `เปลี่ยนรหัสแอดมินตรงนี้` ท้ายไฟล์เป็นรหัสผ่านแอดมิน แล้วกด Run
3. ไปที่ Project Settings > API คัดลอก Project URL และ anon public key ใส่ใน `config.js`

## 2) ขึ้น GitHub Pages
1. สร้าง repo ใหม่ แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (index.html, config.js, logo.png, .nojekyll)
2. Settings > Pages > Source: Deploy from a branch > main / root > Save
3. เปิดลิงก์ https://<ชื่อผู้ใช้>.github.io/<ชื่อ repo>/

anon key ออกแบบมาให้อยู่ในหน้าเว็บได้ ความปลอดภัยคุมด้วยกฎใน supabase.sql

## แอดมิน
แท็บ ผู้เล่น > "เข้าสู่โหมดแอดมิน" ใส่รหัสผ่านที่ตั้งไว้ จะเห็นปุ่มรหัสใหม่/ลบสมาชิก
