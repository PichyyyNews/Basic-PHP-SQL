# 🗺️ PHP Web Development Curriculum: จากพื้นฐานสู่ระบบ CRUD สมบูรณ์แบบ

ยินดีต้อนรับสู่ชุดเอกสารประกอบการสอนภาษา PHP และการพัฒนาเว็บแอปพลิเคชัน (Web Development) แบบเจาะลึก เอกสารชุดนี้ได้รับการออกแบบและเรียงลำดับเนื้อหาอย่างเป็นขั้นตอนตั้งแต่ระดับเริ่มต้น จนถึงการสร้างระบบ CRUD เต็มรูปแบบ พร้อมนำไปใช้เป็นสื่อการสอน สไลด์บรรยาย ใบงาน หรือคู่มือแล็บได้ทันที

---

## 📌 แผนผังลำดับการเรียนรู้ (Learning Roadmap)

```mermaid
flowchart TD
    subgraph Phase1["ภาค 1: พื้นฐานภาษา PHP (Core Fundamentals)"]
        L1["บทที่ 01: ไวยากรณ์, ตัวแปร, Data Types & ตัวดำเนินการคำนวณ"]
        L2["บทที่ 02: ตัวดำเนินการเปรียบเทียบ, ตรรกศาสตร์ & Expression"]
        L3["บทที่ 03: โครงสร้างควบคุมเงื่อนไข (if/switch) และการวนซ้ำ (Loops)"]
        L1 --> L2 --> L3
    end

    subgraph Phase2["ภาค 2: การจัดการข้อมูลและโมดูล (Data & Modular Structure)"]
        L4["บทที่ 04: ตัวแปรชุด (Arrays) และ foreach Loop"]
        L5["บทที่ 05: ฟังก์ชัน (Functions) และการแยกไฟล์ (Modular Code)"]
        L3 --> L4 --> L5
    end

    subgraph Phase3["ภาค 3: การพัฒนาเว็บแบบไดนามิก (Dynamic Web & State)"]
        L6["บทที่ 06: การรับ-ส่งข้อมูลฟอร์ม (GET & POST) และ Data Validation"]
        L7["บทที่ 07: ระบบ Session & Cookie (State Management)"]
        L8["บทที่ 08: การอัปโหลดไฟล์ (File Upload) & Security"]
        L5 --> L6 --> L7 --> L8
    end

    subgraph Phase4["ภาค 4: ฐานข้อมูลและการสร้างระบบ CRUD (Database & Full Web App)"]
        L9["บทที่ 09: ฐานข้อมูล MySQL และภาษา SQL ขั้นพื้นฐาน-ปานกลาง"]
        L10["บทที่ 10: การเชื่อมต่อฐานข้อมูล PHP ด้วย PDO & Prepared Statements"]
        L11["บทที่ 11: โครงงานสร้างระบบ Web CRUD สมบูรณ์แบบ (Full Project)"]
        L8 --> L9 --> L10 --> L11
    end
```

---

## 📂 สารบัญไฟล์เอกสารในชุดบทเรียนทั้งหมด (บทที่ 01 - 11)

| ไฟล์ | ชื่อบทเรียน | หัวข้อสำคัญ |
| :--- | :--- | :--- |
| [`00_PHP_Curriculum_Roadmap.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/00_PHP_Curriculum_Roadmap.md) | **Curriculum Roadmap** | ภาพรวมหลักสูตร, แผนการสอน, สารบัญรวมทุกบท |
| [`00_XAMPP_And_phpMyAdmin_Guide.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/00_XAMPP_And_phpMyAdmin_Guide.md) | **คู่มือการใช้งาน XAMPP & phpMyAdmin** | ขั้นตอนการกด Start Apache/MySQL, การใช้งาน htdocs, การสร้าง Database/Table, การรัน SQL ผ่านแท็บ SQL, และการ Import/Export ใน phpMyAdmin |
| [`01_PHP_Basics_And_Fundamentals.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/01_PHP_Basics_And_Fundamentals.md) | **01: Basics & Fundamentals** | ขั้นตอนเปิด XAMPP รัน PHP บน htdocs, ไวยากรณ์ PHP, `echo` vs `print`, ชนิดข้อมูล, Type Casting, ค่าคงที่ `define()`, Superglobals เบื้องต้น, ฟังก์ชัน `isset`/`empty`/`var_dump`, ตัวดำเนินการคำนวณ (`+`, `-`, `*`, `/`, `%`, `**`), แบบฝึกหัดคำนวณ |
| [`02_PHP_Operators_And_Expressions.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/02_PHP_Operators_And_Expressions.md) | **02: Operators & Expressions** | เปรียบเทียบ `==` vs `===`, `!=` vs `!==`, Spaceship Operator (`<=>`), ตรรกศาสตร์ `&&`, `\|\|`, `!`, `and`, `or`, `xor`, Prefix vs Postfix (`++$a`, `$a++`), Ternary (`?:`), Null Coalescing (`??`), ลำดับความสำคัญของตัวดำเนินการ |
| [`03_PHP_Control_Structures_And_Loops.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/03_PHP_Control_Structures_And_Loops.md) | **03: Control Structures & Loops** | `if`, `else`, `elseif`, `switch...case` (break, default, fall-through), ลูป `while`, `do...while`, `for`, คำสั่งควบคุมลูป `break`/`continue`, Workshop สร้างตารางแม่สูตรคูณ |
| [`04_PHP_Arrays_And_Foreach.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/04_PHP_Arrays_And_Foreach.md) | **04: Arrays & foreach Loop** | Indexed Array, Associative Array, Multidimensional Array, ฟังก์ชัน Array สำคัญ (`count`, `in_array`, `array_sum`, `array_column`), การลูปข้อมูลแสดงบนตาราง HTML Table |
| [`05_PHP_Functions_And_Modular_Code.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/05_PHP_Functions_And_Modular_Code.md) | **05: Functions & Modular Structure** | Custom Functions, Parameters, Return Value, Type Hinting (PHP 7/8), Variable Scope (Local vs Global), การแยกไฟล์ Header/Navbar/Footer ด้วย `require_once` |
| [`06_PHP_Form_Handling_And_Validation.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/06_PHP_Form_Handling_And_Validation.md) | **06: Form Handling & Validation** | `$_GET` vs `$_POST`, Form Controls (Text, Radio, Checkbox, Dropdown), Data Validation & Sanitization, ป้องกัน XSS ด้วย `htmlspecialchars()`, ตัวอย่างแบบฟอร์มลงทะเบียน Sticky Form |
| [`07_PHP_Sessions_And_Cookies.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/07_PHP_Sessions_And_Cookies.md) | **07: Sessions & Cookies** | เข้าใจ HTTP Stateless, Cookie vs Session, `setcookie()`, `session_start()`, `$_SESSION`, Workshop: ระบบ Login/Logout และการทำ Route Guard ป้องกันหน้า Dashboard, Flash Messages |
| [`08_PHP_File_Uploads.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/08_PHP_File_Uploads.md) | **08: File Uploads & Security** | `$_FILES` และ Error Codes, การตรวจสอบ MIME Type และนามสกุล Whitelist, การจำกัดขนาดไฟล์, การสุ่มชื่อไฟล์ป้องกัน Web Shell, การย้ายไฟล์ด้วย `move_uploaded_file()` |
| [`09_MySQL_Database_And_SQL_Fundamentals.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/09_MySQL_Database_And_SQL_Fundamentals.md) | **09: MySQL & SQL Fundamentals** | RDBMS Concept, Table, Primary Key, Data Types (`INT`, `VARCHAR`, `DECIMAL`, `DATETIME`), คำสั่ง SQL (CREATE TABLE, INSERT, SELECT, WHERE, LIKE, ORDER BY, LIMIT, UPDATE, DELETE) |
| [`10_PHP_PDO_Database_Connection.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/10_PHP_PDO_Database_Connection.md) | **10: PHP PDO & Prepared Statements** | ทำไมต้องใช้ PDO, Connection with DSN & `try...catch`, ช่องโหว่ SQL Injection และวิธีป้องกันด้วย Prepared Statements (Named/Positional Parameters), `fetch()` vs `fetchAll()` |
| [`11_PHP_Full_CRUD_Web_Project.md`](file:///c:/Users/Newsk/Downloads/WEBPHP/11_PHP_Full_CRUD_Web_Project.md) | **11: Full CRUD Web Application Project** | โครงงานระบบจัดการสินค้าและคลังสินค้า (Product Inventory System) ครบวงจร Create, Read, Update, Delete, Search, Image Upload, SweetAlert/Bootstrap 5 UI |

---

## 🎯 จุดเด่นของชุดบทเรียนนี้
1. **ครบถ้วนตั้งแต่ 0 จนถึงระดับทำเว็บจริง**: เรียงลำดับจากง่ายไปยากอย่างต่อเนื่อง ไม่มีการกระโดดข้ามขั้น
2. **โค้ดทำงานได้จริง 100%**: ทุกตัวอย่างผ่านการออกแบบตามมาตรฐาน PHP 8.x
3. **เน้นความปลอดภัย (Security First)**: ป้องกันช่องโหว่พื้นฐานยอดฮิตครบถ้วน ได้แก่ **SQL Injection**, **XSS (Cross-Site Scripting)** และการอัปโหลดไฟล์อันตราย
4. **มีแบบฝึกหัดและโจทย์ท้ายบททุกตอน**: เหมาะสำหรับนำไปตั้งเป็นโจทย์การบ้าน หรือแบบทดสอบประเมินผล
