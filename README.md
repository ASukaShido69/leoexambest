# Leo Exam - ระบบทำข้อสอบตำรวจสัญญาบัตร ปี 2568

## ภาพรวม
Leo Exam เป็นระบบเว็บแอปพลิเคชันสำหรับฝึกซ้อมข้อสอบตำรวจสัญญาบัตร ปี 2568 พัฒนาด้วย React.js และ Node.js พร้อมระบบจัดการชุดข้อสอบที่ยืดหยุ่นและระบบ Admin ที่ครบครัน

## ฟีเจอร์หลัก

### ระบบชุดข้อสอบ
- **ชุดข้อสอบแบบยืดหยุ่น**: สร้างชุดข้อสอบได้หลายชุดตามการกระจายหมวดวิชาที่กำหนด
- **การกระจายหมวดวิชาใหม่**:
  - คณิตศาสตร์: 30 ข้อ
  - ภาษาไทย: 25 ข้อ
  - คอมพิวเตอร์ (เทคโนโลยีสารสนเทศ): 25 ข้อ
  - ภาษาอังกฤษ: 30 ข้อ
  - สังคม วัฒนธรรม จริยธรรม อาเซียน: 20 ข้อ
  - กฎหมาย: 20 ข้อ
- **การตั้งเวลา**: กำหนดเวลาทำข้อสอบได้ตามต้องการ (เช่น 180 นาที)

### ระบบ Admin ครบครัน
- **จัดการชุดข้อสอบ**: สร้าง/แก้ไข/ลบชุดข้อสอบ พร้อมการกระจายหมวดวิชา
- **จัดการข้อสอบ**: CRUD operations สำหรับข้อสอบทั้งหมด
- **นำเข้า/ส่งออก CSV**: รองรับรูปแบบ CSV ใหม่
- **บันทึกการทำงาน**: แสดง logs การนำเข้าข้อมูลแบบละเอียด
- **ระบบค้นหาและกรอง**: ค้นหาตามคำถาม หมวดวิชา และระดับความยาก

### ระบบสอบออนไลน์
- **Timer แบบเรียลไทม์**: นับถอยหลังพร้อมการเตือน
- **ระบบนำทาง**: เลื่อนไปข้อต่อไป/ก่อนหน้า
- **การบันทึกผลคะแนน**: วิเคราะห์คะแนนตามหมวดวิชา
- **การทบทวนคำตอบ**: ดูเฉลยและคำอธิบาย

## การติดตั้ง

### 1. ติดตั้ง Dependencies
```bash
npm install
```

### 2. รันระบบ
```bash
npm run dev
```

เซิร์ฟเวอร์จะรันที่ `http://localhost:5000`

## โครงสร้างโปรเจค

```
├── client/                 # Frontend React.js
│   ├── src/
│   │   ├── components/     # UI Components
│   │   │   ├── ui/        # Base UI Components
│   │   │   ├── exam-set-form.tsx      # ฟอร์มจัดการชุดข้อสอบ
│   │   │   ├── question-form.tsx      # ฟอร์มจัดการข้อสอบ
│   │   │   └── question-management.tsx # หน้าจัดการข้อสอบ
│   │   ├── pages/         # หน้าต่างๆ
│   │   │   ├── admin.tsx  # หน้า Admin
│   │   │   ├── exam.tsx   # หน้าทำข้อสอบ
│   │   │   ├── home.tsx   # หน้าหลัก
│   │   │   └── results.tsx # หน้าผลคะแนน
│   │   ├── hooks/         # Custom Hooks
│   │   └── lib/           # Utilities
├── server/                # Backend Node.js/Express
│   ├── index.ts          # Entry point
│   ├── routes.ts         # API Routes
│   └── storage.ts        # Data Storage Layer
├── shared/               # Shared Types/Schemas
│   └── schema.ts         # Database Schema & Types
└── README.md
```

## API Endpoints

### Exam Sets (ชุดข้อสอบ)
- `GET /api/exam-sets` - รายการชุดข้อสอบทั้งหมด
- `POST /api/exam-sets` - สร้างชุดข้อสอบใหม่
- `PUT /api/exam-sets/:id` - แก้ไขชุดข้อสอบ
- `DELETE /api/exam-sets/:id` - ลบชุดข้อสอบ

### Questions (ข้อสอบ)
- `GET /api/questions` - รายการข้อสอบทั้งหมด
- `POST /api/questions` - สร้างข้อสอบใหม่
- `PUT /api/questions/:id` - แก้ไขข้อสอบ
- `DELETE /api/questions/:id` - ลบข้อสอบ
- `GET /api/mock-exam?examSetId=:id` - สุ่มข้อสอบตามชุดข้อสอบ

### CSV Operations
- `POST /api/questions/import` - นำเข้าข้อสอบจาก CSV
- `GET /api/questions/export` - ส่งออกข้อสอบเป็น CSV

### Exam Results
- `GET /api/exam-results` - ผลการสอบทั้งหมด
- `POST /api/exam-results` - บันทึกผลการสอบ

## รูปแบบ CSV สำหรับนำเข้าข้อสอบ

```csv
subject,question,option_a,option_b,option_c,option_d,correct_answer,explanation
ความรู้ความสามารถทั่วไป (คณิตศาสตร์),2 + 3 = ?,4,5,6,7,b,การบวกเลขง่ายๆ
ภาษาไทย,คำว่า สวัสดี หมายความว่าอะไร,ลาก่อน,สวัสดี,ขอบคุณ,ขอโทษ,b,สวัสดีเป็นคำทักทาย
```

### คำอธิบายฟิลด์:
- `subject`: หมวดวิชา
- `question`: คำถาม
- `option_a`, `option_b`, `option_c`, `option_d`: ตัวเลือก
- `correct_answer`: คำตอบที่ถูก (a, b, c, หรือ d)
- `explanation`: คำอธิบาย

## การใช้งานระบบ Admin

### 1. เข้าสู่ระบบ
- รหัสผ่าน: `admin123` หรือกด "ข้าม" เพื่อเข้าใช้งานโดยตรง

### 2. จัดการชุดข้อสอบ
- สร้างชุดข้อสอบใหม่ด้วยการกระจายหมวดวิชาที่กำหนดเอง
- แก้ไขเวลาทำข้อสอบ และคำอธิบาย
- เปิด/ปิดการใช้งานชุดข้อสอบ

### 3. จัดการข้อสอบ
- เพิ่มข้อสอบใหม่ทีละข้อ
- นำเข้าข้อสอบจากไฟล์ CSV
- ค้นหาและกรองข้อสอบ
- แก้ไข/ลบข้อสอบ

### 4. ดูบันทึกการทำงาน
- บันทึกการนำเข้าข้อมูล แสดงผลสำเร็จ/ข้อผิดพลาด
- สถิติการใช้งานระบบ

## เทคโนโลยีที่ใช้

### Frontend
- **React.js 18** - UI Framework
- **TypeScript** - Type Safety
- **Tailwind CSS** - Styling
- **Radix UI** - UI Components
- **TanStack Query** - State Management
- **Wouter** - Routing
- **React Hook Form** - Form Handling

### Backend
- **Node.js** - Runtime
- **Express.js** - Web Framework
- **TypeScript** - Type Safety
- **Zod** - Schema Validation
- **Drizzle ORM** - Database ORM

### Database
- **PostgreSQL** - Database (รองรับ Neon Database)
- **In-Memory Storage** - สำหรับ Development

## การ Deploy

### 1. Production Build
```bash
npm run build
```

### 2. Environment Variables
```env
DATABASE_URL=postgresql://...
NODE_ENV=production
```

### 3. Deploy ผ่าน Replit
- กดปุ่ม "Deploy" ใน Replit
- ระบบจะจัดการ TLS, Health Checks, และ Custom Domain ให้อัตโนมัติ

## การพัฒนาเพิ่มเติม

### เพิ่มหมวดวิชาใหม่
1. อัพเดท `DEFAULT_EXAM_SETS` ใน `shared/schema.ts`
2. เพิ่มตัวเลือกใน `question-management.tsx`
3. อัพเดทฟอร์มในระบบ Admin

### เพิ่มฟีเจอร์ใหม่
1. สร้าง Component ใหม่ใน `client/src/components/`
2. เพิ่ม API Route ใน `server/routes.ts`
3. อัพเดท Schema ใน `shared/schema.ts`

## การแก้ไขปัญหา

### ข้อสอบไม่แสดงผล
- ตรวจสอบการกระจายหมวดวิชาในชุดข้อสอบ
- ตรวจสอบว่ามีข้อสอบเพียงพอในแต่ละหมวดวิชา

### การนำเข้า CSV ผิดพลาด
- ตรวจสอบรูปแบบ CSV ให้ตรงกับที่กำหนด
- ดู Error logs ในหน้า Admin

### Performance
- ใช้ Pagination สำหรับข้อมูลจำนวนมาก
- Cache ข้อมูลด้วย TanStack Query

## ผู้พัฒนา
- สร้างโดย Replit Agent
- ออกแบบสำหรับการสอบตำรวจสัญญาบัตร ปี 2568

## License
MIT License - สามารถใช้งานและแก้ไขได้อย่างอิสระ