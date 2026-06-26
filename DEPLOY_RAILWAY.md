# Deploy BanBanTCG ขึ้น Railway

## ⚠️ ขั้นแรก: ความปลอดภัย (ต้องทำก่อน push ขึ้น git)

ตรวจพบว่า `.env` ตัวจริง (มี APP_KEY) ถูก commit เข้า git ไปแล้ว ถ้า repo
`Pongpaii/BanBanTCG_v2` เป็น public repo ต้องทำตามนี้:

```bash
# 1. ลบ .env, vendor, node_modules จาก git tracking (แต่ยังเก็บไฟล์ไว้ในเครื่อง)
git rm -r --cached .env vendor node_modules

# 2. เพิ่มไฟล์ .gitignore ที่เตรียมไว้ให้แล้ว (ดูไฟล์ .gitignore ในโปรเจกต์)

# 3. generate APP_KEY ใหม่ เพราะตัวเก่าหลุดไปแล้วในประวัติ git
php artisan key:generate

# 4. commit
git add .gitignore nixpacks.toml
git commit -m "Add .gitignore, remove env/vendor from tracking, prep for Railway"
git push
```

> ถ้าอยากลบ `.env` เก่าออกจาก **ประวัติ** git ทั้งหมดด้วย (ไม่ใช่แค่ commit ล่าสุด)
> ต้องใช้ `git filter-repo` หรือสร้าง repo ใหม่ — แต่ถ้าเป็นโปรเจกต์เรียน ไม่ได้มีข้อมูลลับจริง
> การ generate key ใหม่ + ลบจาก tracking ตอนนี้ก็เพียงพอแล้ว

## ขั้นตอน Deploy บน Railway

### 1. สร้างโปรเจกต์ Railway
- เข้า [railway.com](https://railway.com) → Login ด้วย GitHub
- New Project → Deploy from GitHub repo → เลือก `Pongpaii/BanBanTCG_v2`

### 2. เพิ่ม MySQL
- ในหน้าโปรเจกต์ → "+ New" → Database → Add MySQL
- Railway จะสร้าง MySQL instance และตัวแปร env ให้อัตโนมัติ (เช่น `MYSQLHOST`, `MYSQLPORT`, `MYSQLDATABASE`, `MYSQLUSER`, `MYSQLPASSWORD`)

### 3. ตั้งค่า Environment Variables ของ service เว็บแอป
ไปที่ service ของแอป (ไม่ใช่ MySQL) → Variables → เพิ่ม:

```
APP_NAME=BanBanTCG
APP_ENV=production
APP_KEY=<ค่าที่ได้จาก php artisan key:generate>
APP_DEBUG=false
APP_URL=https://<ชื่อโปรเจกต์>.up.railway.app

DB_CONNECTION=mysql
DB_HOST=${{MySQL.MYSQLHOST}}
DB_PORT=${{MySQL.MYSQLPORT}}
DB_DATABASE=${{MySQL.MYSQLDATABASE}}
DB_USERNAME=${{MySQL.MYSQLUSER}}
DB_PASSWORD=${{MySQL.MYSQLPASSWORD}}

SESSION_DRIVER=database
LOG_CHANNEL=stderr
```

(Railway รองรับการอ้างถึง variable ของ service อื่นด้วย syntax `${{ServiceName.VAR}}`
— ตั้งชื่อ service MySQL ให้ตรงในการอ้างอิงนี้)

### 4. ตรวจสอบไฟล์ build config
ไฟล์ `nixpacks.toml` ที่เตรียมไว้ในโปรเจกต์แล้วจะบอก Railway ให้:
- ติดตั้ง PHP 8.2 + Composer + Node.js
- รัน `composer install`, `npm install`, `npm run build`
- รัน migration อัตโนมัติ + เปิดเซิร์ฟเวอร์ตอน start

### 5. Deploy
- กด Deploy (หรือ push โค้ดขึ้น GitHub แล้ว Railway จะ auto-deploy)
- ดู Logs ในแท็บ Deployments เพื่อเช็ค error

### 6. (ถ้าต้องการ) Seed ข้อมูลตัวอย่าง
เปิด Railway CLI หรือใช้ "Run command" ในแดชบอร์ดเพื่อรันครั้งเดียว:
```bash
php artisan db:seed --class=CardSeeder
```

## หมายเหตุสำคัญ
- รูปการ์ดอยู่ใน `public/images/` ซึ่งจะถูก deploy ไปพร้อมโค้ด — ไม่ต้องตั้ง cloud storage แยก ✅
- ถ้าในอนาคตมีระบบ "อัปโหลดรูปจากผู้ใช้" (เช่นหน้า /addcard ที่ให้กรอก image_url) ต้องระวังว่า
  Railway's filesystem ไม่ persistent ระหว่าง deploy — ถ้าจะให้ผู้ใช้อัปโหลดไฟล์จริงต้องใช้
  S3-compatible storage (Railway มี volume แต่ไม่เหมาะกับไฟล์สาธารณะถาวร)
