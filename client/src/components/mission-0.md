# Mission 0

## NPM คืออะไร

หน้าที่หลักของมันคือการทำ Dependency Management ช่วย Resolve version และจัดการดาวน์โหลดผ่าน CLI เช่น คำสั่ง npm install เพื่อดึง Third-party libraries มาใช้งานโดยอัตโนมัติ

## Vite คืออะไร

Build tool สำหรับ frontend — ทำหน้าที่เป็น dev server ที่รันโปรเจกต์ระหว่างพัฒนาให้เร็วมาก และ bundle โค้ดให้พร้อม deploy ด้วย ต่างจาก Create React App ตรงที่เปิดหน้าเว็บเร็วกว่าชัดเจน เพราะไม่ต้อง compile ทุกไฟล์ก่อน

### package.json

คือไฟล์ Manifest ที่เก็บ Metadata ทั้งหมดของโปรเจกต์ ตั้งแต่ชื่อ เวอร์ชัน ไปจนถึงการแยกแยะระหว่าง Dependencies และ DevDependencies นอกจากนี้ยังเก็บ Scripts สำหรับรันคำสั่งต่างๆ ในโปรเจกต์ด้วย

### node_modules

โฟลเดอร์เก็บ library ทั้งหมดที่ติดตั้งมา — ไม่ต้องแตะ ไม่ต้อง commit ขึ้น git

### .gitignore

บอก git ว่าไฟล์/โฟลเดอร์ไหนไม่ต้อง track เช่น node_modules เพราะมันใหญ่และ generate ใหม่ได้เสมอ

### App.jsx

Component หลักของแอป — ทุกอย่างที่แสดงผลบนหน้าเว็บจะผ่านมาที่นี่ก่อน เป็น Root Component หลักในระดับ Application Level ที่ทำหน้าที่เป็นจุดเริ่มต้นของการเรนเดอร์ UI
