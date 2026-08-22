# บทที่ 09: ฐานข้อมูล MySQL และภาษา SQL ขั้นพื้นฐาน-ปานกลาง

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจแนวคิดของระบบฐานข้อมูลเชิงสัมพันธ์ (Relational Database Management System - RDBMS)
> 2. รู้จักชนิดข้อมูล (Data Types) สำคัญใน MySQL เช่น `INT`, `VARCHAR`, `DECIMAL`, `DATETIME`
> 3. สามารถเขียนคำสั่ง SQL สำหรับสร้างฐานข้อมูลและตาราง (`CREATE DATABASE`, `CREATE TABLE`)
> 4. เข้าใจและเขียนคำสั่ง SQL 4 กลุ่มพื้นฐานในการจัดการข้อมูลได้อย่างแม่นยำ:
>    - **C (Create):** `INSERT INTO`
>    - **R (Read):** `SELECT`, `WHERE`, `LIKE`, `ORDER BY`, `LIMIT`
>    - **U (Update):** `UPDATE ... SET ... WHERE`
>    - **D (Delete):** `DELETE FROM ... WHERE`

---

## 1. ฐานข้อมูลเชิงสัมพันธ์ (Relational Database) คืออะไร?

ฐานข้อมูลเชิงสัมพันธ์ (RDBMS) เช่น **MySQL** จัดเก็บข้อมูลในลักษณะของ **ตาราง (Table)** 2 มิติ ซึ่งประกอบด้วย:
- **แถว (Row หรือ Record):** ข้อมูล 1 รายการ เช่น ข้อมูลของลูกค้ารายที่ 1
- **คอลัมน์ (Column หรือ Field):** คุณลักษณะของข้อมูล เช่น รหัส, ชื่อ, อีเมล, ราคา
- **Primary Key (คีย์หลัก - PK):** คอลัมน์ที่เก็บค่าเอกลักษณ์เฉพาะตัว **ห้ามซ้ำกันเด็ดขาด** (เช่น รหัสประจำตัว `id`) มักตั้งค่าให้รันอัตโนมัติ (`AUTO_INCREMENT`)

```text
Table: products (ตารางสินค้า)
┌────┬─────────────────────┬──────────┬───────┬─────────────────────┐
│ id │ name                │ price    │ stock │ created_at          │
├────┼─────────────────────┼──────────┼───────┼─────────────────────┤
│ 1  │ Laptop ASUS ROG     │ 35900.00 │ 10    │ 2026-08-20 10:00:00 │
│ 2  │ Wireless Mouse      │ 590.00   │ 50    │ 2026-08-20 10:05:00 │
│ 3  │ Mechanical Keyboard │ 2190.00  │ 15    │ 2026-08-20 10:10:00 │
└────┴─────────────────────┴──────────┴───────┴─────────────────────┘
```

---

## 2. ชนิดข้อมูล (Data Types) ที่ใช้บ่อยใน MySQL

| ชนิดข้อมูล | คำอธิบาย | ตัวอย่างการใช้งาน |
| :--- | :--- | :--- |
| `INT` | ตัวเลขจำนวนเต็ม (-2 พันล้าน ถึง +2 พันล้าน) | รหัส ID, จำนวนสต็อก (`stock`) |
| `DECIMAL(10,2)` | ตัวเลขทศนิยมความแม่นยำสูง (10 หลัก ทศนิยม 2 ตำแหน่ง) | ราคาสินค้า (`price`), ยอดเงิน |
| `VARCHAR(length)` | ข้อความความยาวจำกัด (เช่น `VARCHAR(255)`) | ชื่อ, อีเมล, เบอร์โทรศัพท์, รหัสผ่าน Hash |
| `TEXT` | ข้อความยาวมาก (เก็บได้ถึง 65,535 ตัวอักษร) | รายละเอียดสินค้า, เนื้อหาบทความ |
| `DATE` | วันที่ (รูปแบบ `YYYY-MM-DD`) | วันเกิด (`2000-12-31`) |
| `DATETIME` / `TIMESTAMP` | วันที่และเวลา (`YYYY-MM-DD HH:MM:SS`) | เวลาที่สร้างข้อมูล (`created_at`) |
| `TINYINT(1)` / `BOOLEAN` | ค่าตรรกะ (0 = false, 1 = true) | สถานะเปิด/ปิดใช้งาน (`is_active`) |

---

## 3. ขั้นตอนการใช้งาน XAMPP และ phpMyAdmin จัดการฐานข้อมูล

### 3.1 การเปิดใช้งาน MySQL ใน XAMPP
1. เปิดโปรแกรม **XAMPP Control Panel**
2. มองหาแถว **MySQL** แล้วกดปุ่ม **`Start`** (แถบจะเปลี่ยนเป็น **สีเขียว** พร้อมแสดง Port `3306`)
3. เข้าสู่ **phpMyAdmin** ได้ 2 วิธี:
   - กดปุ่ม **`Admin`** ที่อยู่หลังปุ่ม Start ในแถว MySQL
   - หรือเปิดเบราว์เซอร์แล้วพิมพ์ URL: `http://localhost/phpmyadmin`

---

### 3.2 การสร้างฐานข้อมูล (Database) ผ่าน phpMyAdmin

#### วิธีที่ 1: สร้างผ่านหน้าจอ GUI
1. คลิกเมนู **`Databases`** (หรือคลิก **`New`** ที่แถบเมนูซ้ายมือ)
2. ในช่อง **Database name:** พิมพ์ชื่อ `shop_db`
3. ในช่อง **Collation:** เลือกเป็น `utf8mb4_unicode_ci` (รองรับภาษาไทย 100%)
4. กดปุ่ม **`Create`** (สร้าง)

#### วิธีที่ 2: รันคำสั่ง SQL ผ่านแท็บ SQL (แนะนำ)
1. คลิกที่แท็บ **`SQL`** ด้านบนสุด
2. นำโค้ดด้านล่างไปวางในกล่องข้อความ:
   ```sql
   -- 1. สร้างฐานข้อมูลใหม่
   CREATE DATABASE IF NOT EXISTS `shop_db`
   CHARACTER SET utf8mb4 
   COLLATE utf8mb4_unicode_ci;

   -- 2. เลือกใช้งานฐานข้อมูล
   USE `shop_db`;

   -- 3. สร้างตารางสินค้า (products)
   CREATE TABLE IF NOT EXISTS `products` (
       `id` INT AUTO_INCREMENT PRIMARY KEY,
       `name` VARCHAR(200) NOT NULL,
       `description` TEXT NULL,
       `price` DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
       `stock` INT NOT NULL DEFAULT 0,
       `image` VARCHAR(255) NULL,
       `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP,
       `updated_at` DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
   ```
3. กดปุ่ม **`Go`** (หรือ **ดำเนินการ**) ที่มุมขวาล่างเพื่อประมวลผลคำสั่ง
4. เมื่อสำเร็จจะขึ้นข้อความสีเขียวแจ้งผล และตาราง `products` จะปรากฏที่แถบซ้ายมือ

---

## 4. คำสั่ง SQL สำหรับการจัดการข้อมูล (DML) 4 หัวใจหลัก

### 4.1 Create: เพิ่มข้อมูลลงในตาราง (`INSERT INTO`)
```sql
-- เพิ่มข้อมูล 1 แถว
INSERT INTO `products` (`name`, `description`, `price`, `stock`, `image`)
VALUES ('Mechanical Keyboard', 'คีย์บอร์ดปุ่มกดสัมผัสยอดเยี่ยม ไฟ RGB', 2490.00, 15, 'keyboard.jpg');

-- เพิ่มข้อมูลพร้อมกันหลายแถว
INSERT INTO `products` (`name`, `price`, `stock`) VALUES
('Wireless Mouse Pro', 890.00, 30),
('Monitor 27 นิ้ว 144Hz', 6500.00, 8),
('USB-C Hub 7-in-1', 450.00, 25);
```

---

### 4.2 Read: ดึงข้อมูลมาแสดงผล (`SELECT`)

#### การเลือกข้อมูลทั้งหมดหรือเฉพาะคอลัมน์
```sql
-- เลือกทุกคอลัมน์
SELECT * FROM `products`;

-- เลือกเฉพาะคอลัมน์ที่ต้องการ (แนะนำ เพื่อประสิทธิภาพ)
SELECT `id`, `name`, `price` FROM `products`;
```

#### การกรองข้อมูลด้วยเงื่อนไข (`WHERE`)
```sql
-- สินค้าที่มีราคามากกว่า 1,000 บาท
SELECT * FROM `products` WHERE `price` > 1000;

-- สินค้าที่ราคาอยู่ระหว่าง 500 ถึง 3,000 บาท
SELECT * FROM `products` WHERE `price` BETWEEN 500 AND 3000;

-- สินค้าที่มีสต็อกเหลือน้อยกว่า 10 ชิ้น และราคามากกว่า 1,000 บาท
SELECT * FROM `products` WHERE `stock` < 10 AND `price` > 1000;
```

#### การค้นหาข้อความด้วย `LIKE` (Wildcard `%`)
```sql
-- ค้นหาสินค้าที่มีคำว่า "Mouse" อยู่ในชื่อ (หน้าหรือหลังคำว่า Mouse เป็นอะไรก็ได้)
SELECT * FROM `products` WHERE `name` LIKE '%Mouse%';
```

#### การเรียงลำดับข้อมูล (`ORDER BY`)
```sql
-- เรียงราคาจาก น้อย ไป มาก (ASC: Ascending - ค่าเริ่มต้น)
SELECT * FROM `products` ORDER BY `price` ASC;

-- เรียงตามเวลาที่สร้างล่าสุดจาก ใหม่ ไป เก่า (DESC: Descending)
SELECT * FROM `products` ORDER BY `created_at` DESC;
```

#### การจำกัดจำนวนข้อมูลและการทำ Pagination (`LIMIT`)
```sql
-- ดึงข้อมูลเพียง 5 แถวแรก
SELECT * FROM `products` LIMIT 5;

-- ข้าม 10 แถวแรก แล้วดึงมา 5 แถว (สำหรับหน้า 3 ในการแบ่งหน้า)
-- ไวยากรณ์: LIMIT Offset, Count
SELECT * FROM `products` LIMIT 10, 5;
```

---

### 4.3 Update: แก้ไขข้อมูลในตาราง (`UPDATE`)

> [!WARNING]
> **คำเตือนอันตรายระดับสูงสุด:**  
> คำสั่ง `UPDATE` ต้องมีเงื่อนไข `WHERE` เสมอ! หากลืมใส่ `WHERE id = ...` ข้อมูล **ทุกแถวในตารางจะถูกแก้เป็นค่าเดียวกันทั้งหมดทันที!**

```sql
-- อัปเดตราคาและสต็อกของสินค้าที่มี id = 1
UPDATE `products` 
SET `price` = 2290.00, 
    `stock` = 20 
WHERE `id` = 1;
```

---

### 4.4 Delete: ลบข้อมูลออกจากตาราง (`DELETE`)

> [!CAUTION]
> **คำเตือนอันตราย:**  
> คำสั่ง `DELETE` ต้องมีเงื่อนไข `WHERE` เสมอ มิฉะนั้นข้อมูลทั้งหมดในตารางจะถูกลบทิ้งอย่างถาวร!

```sql
-- ลบสินค้าที่มี id = 3 เพียงแถวเดียว
DELETE FROM `products` WHERE `id` = 3;
```

---

## 5. สรุปภาพรวมคำสั่ง SQL และความสอดคล้องกับ CRUD

| การทำงาน | คำสั่ง SQL | เมธอด HTTP ที่นิยมจับคู่ |
| :--- | :--- | :--- |
| **C** - Create | `INSERT INTO ...` | `POST` |
| **R** - Read | `SELECT ... FROM ... WHERE ...` | `GET` |
| **U** - Update | `UPDATE ... SET ... WHERE ...` | `POST` / `PUT` |
| **D** - Delete | `DELETE FROM ... WHERE ...` | `POST` / `GET` (ผ่าน Action) |

---

## 📝 แบบฝึกหัดท้ายบทที่ 09

1. **โจทย์ที่ 1 (DDL Table Creation):**  
   จงเขียนคำสั่ง SQL สร้างตาราง `students` ประกอบด้วย: `id` (PK, Auto Increment), `student_code` (VARCHAR 10 ไม่ซ้ำ), `fullname` (VARCHAR 100), `gpa` (DECIMAL 3,2), `registered_at` (DATETIME)
2. **โจทย์ที่ 2 (Data Query):**  
   จงเขียนคำสั่ง SQL ดึงข้อมูลจากตาราง `students` เฉพาะนักเรียนที่มี `gpa` มากกว่าหรือเท่ากับ 3.00 โดยเรียงลำดับจากคนที่มีคะแนนสูงสุดลงมา และเอาเพียง 3 อันดับแรก
3. **โจทย์ที่ 3 (Update & Delete):**  
   จงเขียนคำสั่งอัปเดตเกรดเฉลี่ยของนักเรียนรหัส 'STD001' ให้เป็น 3.85 และคำสั่งลบนักเรียนที่มี `student_code` = 'STD999'
