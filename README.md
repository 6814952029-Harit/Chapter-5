[README.md](https://github.com/user-attachments/files/36477493/README.md)
# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [การเขียนโปรแกรมเครือข่าย]  
เสนอ: [นายวสุพล เผือกนําผล]  
จัดทำโดย: [นายหฤษฎ์ ศรีเดือน] รหัสนักศึกษา 6814952029

## 📌 สรุปแบบฝึกหัด
1. **Multithreading** - ดาวน์โหลดข้อมูลหลาย URL พร้อมกันด้วยการแยก Thread
2. **Asynchronous Programming** - ใช้ `asyncio` และ `aiohttp` ดึงข้อมูลแบบไม่บล็อก
3. **Flask + Docker** - จำลองผู้ใช้หลายคนส่งคำขอไปยังเซิร์ฟเวอร์

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : ซอร์สโค้ดและรูปผลลัพธ์ของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : ซอร์สโค้ดและรูปผลลัพธ์ของแบบฝึกหัดที่ 2
- [📂 Docker](./Docker) : ซอร์สโค้ดและรูปผลลัพธ์ของตัวอย่างที่ 3

## ⚙️ วิธีการรันโปรแกรม
```bash
pip install requests aiohttp
python Multithreading/Multithreading.py
python Asynchronous/Asynchronous.py
```

## 📸 ผลการทำงานและคำอธิบาย

### 🔴 แบบฝึกหัดที่ 1: Multithreading
![ผลลัพธ์ Multithreading]<img width="666" height="207" alt="result_mt" src="https://github.com/user-attachments/assets/b7bf7587-d7a2-4764-ae4a-a7fe6a6c09d0" />

ข้อความ `Starting download` ของทุก URL แสดงไล่เลี่ยกัน โดยไม่ต้องรอให้งานก่อนหน้าเสร็จ
ลำดับของ `Finished download` ขึ้นกับว่าเว็บใดตอบกลับเสร็จก่อน  
ox.ac.uk ตอบ 403 (ปฏิเสธคำขอ) แต่ทุก Thread ยังทำงานจบครบ

### 🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)
![ผลลัพธ์ Asynchronous]<img width="666" height="149" alt="result_async" src="https://github.com/user-attachments/assets/fd2ed456-3a3b-490d-990d-8e5299217b7d" />

งานทั้งหมดทำงานภายใต้ Event Loop ตัวเดียว ระหว่างรอข้อมูลจากเว็บหนึ่ง โปรแกรมสลับไปทำงานอื่นได้
จึงใช้ทรัพยากรน้อยกว่าการสร้าง Thread จำนวนมากเมื่อมี connection สูง

ox.ac.uk ตอบ 403 (ปฏิเสธคำขอ) และ yahoo ตอบ 429 (จำกัดคำขอ) แต่ทุก Task ยังทำงานจบครบ

### 🟢 ตัวอย่างที่ 3: Flask + Docker
![ผลลัพธ์ Docker]<img width="1919" height="1079" alt="result_docker" src="https://github.com/user-attachments/assets/1428ed7d-51e4-4e26-9451-d4eaff2d9aa5" />

รัน Flask server ใน Docker และจำลองผู้ใช้ 10 คนด้วย Multithreading
ใช้ `threading.Lock()` ป้องกันการเขียน log พร้อมกัน
