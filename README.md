# 🚀 Basic-PHP-SQL: หลักสูตรการพัฒนาเว็บด้วย PHP & MySQL สู่ระบบ Full CRUD

ยินดีต้อนรับสู่คลังเอกสารประกอบการสอนและคู่มือการเรียนรู้การเขียนโปรแกรม **PHP** และฐานข้อมูล **MySQL** ตั้งแต่ระดับพื้นฐาน ไวยากรณ์ การจัดการข้อมูล การพัฒนาเว็บแบบไดนามิก จนถึงการสร้างระบบ **CRUD (Create, Read, Update, Delete)** ที่สมบูรณ์แบบและปลอดภัย

---

## 📌 แผนผังการเรียนรู้ (Curriculum Roadmap)

```mermaid
flowchart TD
    subgraph Core["ภาค 1: พื้นฐานภาษา PHP (Core Language)"]
        L1["01: Basics, Variables & Operators"]
        L2["02: Comparison & Logical Operators"]
        L3["03: Control Structures & Loops"]
        L4["04: Arrays & foreach Loop"]
        L5["05: Functions & Modular Code"]
        L1 --> L2 --> L3 --> L4 --> L5
    end

    subgraph Dynamic["ภาค 2: การพัฒนาเว็บและการจัดการสถานะ (Dynamic Web & State)"]
        L6["06: Form Handling & Validation"]
        L7["07: Sessions & Cookies"]
        L8["08: File Uploads & Security"]
        L5 --> L6 --> L7 --> L8
    end

    subgraph Database["ภาค 3: ฐานข้อมูลและการสร้างระบบ CRUD (Database & Full App)"]
        L9["09: MySQL & SQL Fundamentals"]
        L10["10: PHP PDO & Prepared Statements"]
        L11["11: Full CRUD Web Application Project"]
        L8 --> L9 --> L10 --> L11
    end
```

---

## 📂 สารบัญบทเรียนและเอกสารทั้งหมด (Table of Contents)

| ลำดับ | บทเรียน | คำอธิบายและเนื้อหาสำคัญ |
| :---: | :--- | :--- |
| 🗺️ | [**00. แผนผังหลักสูตร (Curriculum Roadmap)**](00_PHP_Curriculum_Roadmap.md) | แผนผังการเรียนรู้ ภาพรวมหลักสูตร และคำแนะนำสำหรับผู้สอน |
| 🛠️ | [**คู่มือการใช้งาน XAMPP & phpMyAdmin**](00_XAMPP_And_phpMyAdmin_Guide.md) | ขั้นตอนการกดปุ่ม Start Apache/MySQL, การใช้งาน htdocs, การสร้าง Database/Table, การรัน SQL ผ่านแท็บ SQL, และการ Import/Export ใน phpMyAdmin |
| 📘 | [**01. พื้นฐานภาษา PHP ไวยากรณ์ และตัวแปร**](01_PHP_Basics_And_Fundamentals.md) | ขั้นตอนเปิด XAMPP รัน PHP บน htdocs, ไวยากรณ์ PHP, `echo` vs `print`, ชนิดข้อมูล, Type Casting, ค่าคงที่ `define()`, Superglobals เบื้องต้น, ฟังก์ชัน `isset`/`empty`/`var_dump`, ตัวดำเนินการคำนวณ (`+`, `-`, `*`, `/`, `%`, `**`), พร้อมเฉลยโจทย์คำนวณ |
| 📘 | [**02. ตัวดำเนินการและการเปรียบเทียบ**](02_PHP_Operators_And_Expressions.md) | เปรียบเทียบ `==` vs `===`, `!=` vs `!==`, Spaceship Operator (`<=>`), ตรรกศาสตร์ `&&`, `\|\|`, `!`, Prefix vs Postfix (`++$a`, `$a++`), Ternary (`?:`), Null Coalescing (`??`), ลำดับความสำคัญของตัวดำเนินการ |
| 📘 | [**03. โครงสร้างควบคุมเงื่อนไขและการวนซ้ำ**](03_PHP_Control_Structures_And_Loops.md) | `if`, `else`, `elseif`, `switch...case` (break, default, fall-through), ลูป `while`, `do...while`, `for`, คำสั่ง `break`/`continue`, Workshop สร้างตารางแม่สูตรคูณ |
| 📙 | [**04. การจัดการตัวแปรชุด (Arrays) และ foreach**](04_PHP_Arrays_And_Foreach.md) | Indexed, Associative, Multidimensional Array, ฟังก์ชันจัดการ Array (`count`, `in_array`, `array_sum`, `array_column`), การวนลูปแสดงผลบน HTML Table |
| 📙 | [**05. ฟังก์ชันและการจัดโครงสร้างโค้ดแบบโมดูลาร์**](05_PHP_Functions_And_Modular_Code.md) | Custom Functions, Parameters, Return Value, Type Hinting (PHP 7/8), Variable Scope, การแยกไฟล์ Header/Navbar/Footer ด้วย `require_once` |
| 📗 | [**06. การรับ-ส่งข้อมูลฟอร์มและการตรวจสอบ (Validation)**](06_PHP_Form_Handling_And_Validation.md) | เปรียบเทียบ `$_GET` vs `$_POST`, Form Controls (Text, Radio, Checkbox, Dropdown), Data Validation, ป้องกัน XSS ด้วย `htmlspecialchars()`, ตัวอย่างฟอร์มลงทะเบียน Sticky Form |
| 📗 | [**07. ระบบ Session และ Cookie (State Management)**](07_PHP_Sessions_And_Cookies.md) | เข้าใจ HTTP Stateless, Cookie vs Session, `setcookie()`, `session_start()`, `$_SESSION`, Workshop: ระบบ Login/Logout และ Route Guard ป้องกันหน้าเว็บ, Flash Messages |
| 📗 | [**08. การอัปโหลดไฟล์ (File Uploads) และความปลอดภัย**](08_PHP_File_Uploads.md) | `$_FILES` และ Error Codes, การตรวจสอบ MIME Type & Whitelist นามสกุล, จำกัดขนาดไฟล์, สุ่มชื่อไฟล์ป้องกัน Web Shell, `move_uploaded_file()` |
| 📕 | [**09. ฐานข้อมูล MySQL และภาษา SQL ขั้นพื้นฐาน**](09_MySQL_Database_And_SQL_Fundamentals.md) | RDBMS Concept, Table, Primary Key, Data Types (`INT`, `VARCHAR`, `DECIMAL`, `DATETIME`), คำสั่ง SQL (CREATE TABLE, INSERT, SELECT, WHERE, LIKE, ORDER BY, LIMIT, UPDATE, DELETE) |
| 📕 | [**10. การเชื่อมต่อฐานข้อมูล PHP ด้วย PDO**](10_PHP_PDO_Database_Connection.md) | ข้อดีของ PDO, Connection DSN & `try...catch`, ช่องโหว่ SQL Injection และวิธีป้องกันด้วย **Prepared Statements** (Named/Positional Parameters), `fetch()` vs `fetchAll()` |
| 🏆 | [**11. โครงงานระบบ Web CRUD สมบูรณ์แบบ (Mini Project)**](11_PHP_Full_CRUD_Web_Project.md) | โครงงานระบบจัดการสินค้าและคลังสินค้า (Product Inventory System) ครบวงจร Create, Read, Update, Delete, ค้นหา (Search), อัปโหลดรูปภาพ, ออกแบบ UI ด้วย Bootstrap 5 |

---

## 🛠️ เครื่องมือที่ใช้ในการเรียนรู้ (Prerequisites & Tools)
- **Web Server Suite:** [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP 8.x + phpMyAdmin)
- **Code Editor:** Visual Studio Code / Cursor / Windsurf
- **Web Browser:** Google Chrome / Firefox / Microsoft Edge
- **CSS Framework:** Bootstrap 5 (โหลดผ่าน CDN พร้อมใช้งานได้ทันที)

---

## 💡 มาตรฐานความปลอดภัยที่ครอบคลุมในหลักสูตร (Security Best Practices)
1. **SQL Injection Prevention:** ใช้งาน PHP Data Objects (PDO) ร่วมกับ Prepared Statements 100%
2. **Cross-Site Scripting (XSS) Prevention:** ป้องกันการแทรกสคริปต์อันตรายด้วย `htmlspecialchars()`
3. **Secure File Uploads:** ตรวจสอบ MIME Type จริง, จำกัดขนาด, ตรวจสอบ Whitelist นามสกุล และสุ่มชื่อไฟล์เพื่อป้องกันการโจมตีแบบ Remote Code Execution (RCE)
4. **Session Security:** ใช้ `session_regenerate_id()` ป้องกัน Session Fixation และตั้งค่า Cookie แบบ HttpOnly

---

## 📄 ใบอนุญาต (License)
เนื้อหาและโค้ดตัวอย่างในคลังเอกสารนี้จัดทำขึ้นเพื่อประโยชน์ทางการศึกษา สามารถนำไปปรับใช้และต่อยอดเพื่อการเรียนการสอนได้อย่างอิสระครับ
