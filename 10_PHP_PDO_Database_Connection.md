# บทที่ 10: การเชื่อมต่อฐานข้อมูลใน PHP ด้วย PDO และ Prepared Statements

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจเหตุผลว่าทำไม **PDO (PHP Data Objects)** จึงเป็นมาตรฐานสากลและปลอดภัยกว่า `mysqli` หรือ `mysql_*` ในอดีต
> 2. เข้าใจอันตรายของช่องโหว่ **SQL Injection** และกลไกที่ **Prepared Statements** ช่วยป้องกันได้ 100%
> 3. สามารถเขียนไฟล์เชื่อมต่อฐานข้อมูลด้วย PDO พร้อมจัดการข้อผิดพลาดด้วย `try...catch (PDOException $e)`
> 4. รู้วิธีส่งคำสั่ง SQL ผ่าน Prepared Statements ทั้งแบบ **Named Parameters (`:param`)** และ **Positional Parameters (`?`)**
> 5. สามารถดึงข้อมูลด้วย `fetch()`, `fetchAll()`, ตรวจสอบแถวด้วย `rowCount()`, และดึงรหัส ID ล่าสุดด้วย `lastInsertId()`

---

## 1. ทำไมต้องใช้ PDO (PHP Data Objects)?

ในอดีต PHP มีวิธีเชื่อมต่อฐานข้อมูลหลายแบบ แต่ในยุคปัจจุบัน **PDO** คือมาตรฐานอันดับหนึ่งของวงการ:

| คุณสมบัติ | ฟังก์ชันเดิม (`mysql_*`) | MySQLi | PDO (PHP Data Objects) ⭐ |
| :--- | :--- | :--- | :--- |
| **สถานะปัจจุบัน** | ❌ **ถูกยกเลิกถาวร (Deprecated)** | ใช้งานได้ (จำกัดเฉพาะ MySQL) | ✅ **มาตรฐานสากล (แนะนำสูงสุด)** |
| **ฐานข้อมูลที่รองรับ** | MySQL เท่านั้น | MySQL เท่านั้น | รองรับ 12+ ชนิด (MySQL, PostgreSQL, SQLite, MS SQL, etc.) |
| **การจัดการ Error** | ตรวจสอบรหัสเอง | ผสมผสาน | ใช้ **Exception (`try...catch`)** สมบูรณ์แบบ |
| **ความปลอดภัย** | ต่ำมาก | รองรับ Prepared Statements | **Prepared Statements ใช้งานง่ายและปลอดภัยสูงสุด** |
| **รูปแบบการเขียน** | เชิงกระบวนการ (Procedural) | รองรับทั้งคู่ | เชิงวัตถุ (Object-Oriented: OOP) |

---

## 2. รู้จักช่องโหว่ SQL Injection และวิธีป้องกัน

### 2.1 SQL Injection เกิดขึ้นได้อย่างไร?
สมมติว่าเราเขียนโค้ดต่อ String ธรรมดาเพื่อค้นหาผู้ใช้:
```php
// ❌ อันตรายอย่างยิ่ง! ห้ามเขียนแบบนี้เด็ดขาด
$username = $_POST['username'];
$password = $_POST['password'];

$sql = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";
```

หากแฮกเกอร์กรอกในช่อง username ว่า:  
`admin' OR '1'='1`

คำสั่ง SQL ที่ส่งไปทำงานจะกลายเป็น:
```sql
SELECT * FROM users WHERE username = 'admin' OR '1'='1' AND password = '...';
```
ผลลัพธ์คือ เงื่อนไข `'1'='1'` จะเป็น **จริงเสมอ** ทำให้แฮกเกอร์สามารถล็อกอินเข้าสู่ระบบในฐานะ Admin ได้ทันทีโดยไม่ต้องรู้รหัสผ่าน!

---

### 2.2 Prepared Statements ป้องกันได้อย่างไร?
Prepared Statements จะแยก **"โครงสร้างคำสั่ง SQL"** ออกจาก **"ข้อมูล (Data)"** โดยส่งโครงสร้างไป Compile ที่ Database Engine ก่อน แล้วส่งข้อมูลตามไปประกบใน Parameter ภายหลัง ทำให้ฐานข้อมูลมองข้อมูลเป็นเพียง Text ธรรมดาเสมอ ไม่มีทางถูกตีความผิดเป็นคำสั่ง SQL ได้เลย

```mermaid
sequenceDiagram
    participant PHP as PHP Script
    participant DB as MySQL Database
    PHP->>DB: 1. ส่งโครงสร้างคำสั่ง (Prepare): SELECT * FROM users WHERE username = :user
    DB-->>PHP: คอมไพล์โครงสร้างเสร็จเรียบร้อย
    PHP->>DB: 2. ส่งข้อมูลประกบ (Execute): [":user" => "admin' OR '1'='1"]
    DB-->>PHP: ค้นหาข้อมูลข้อความตรงตัว ปลอดภัย 100%
```

---

## 3. การสร้างไฟล์เชื่อมต่อฐานข้อมูล PDO (`db.php`)

> [!NOTE]
> **ค่าเริ่มต้นของการเชื่อมต่อฐานข้อมูลในโปรแกรม XAMPP:**  
> - **Host:** `localhost` หรือ `127.0.0.1` (เครื่องเซิร์ฟเวอร์จำลอง)  
> - **Username:** `root` (ผู้ดูแลระบบสูงสุดเริ่มต้น)  
> - **Password:** `""` (เป็นค่าว่าง ไม่มีรหัสผ่านในค่าเริ่มต้นของ XAMPP)  
> - **Port:** `3306` (พอร์ตมาตรฐานของ MySQL)  
> - **ข้อสำคัญ:** ต้องกด **Start** ทั้ง **Apache** และ **MySQL** ใน XAMPP Control Panel ให้ขึ้นสีเขียวก่อนรันโค้ดเสมอ

สร้างไฟล์ `db.php` เพื่อใช้เป็นศูนย์กลางการเชื่อมต่อที่เรียกใช้ได้ทุกที่:

```php
<?php
// การตั้งค่าการเชื่อมต่อฐานข้อมูล
$db_host = "localhost";
$db_name = "shop_db";
$db_user = "root";
$db_pass = ""; // XAMPP เริ่มต้นรหัสผ่านจะว่างเปล่า
$db_port = 3306;
$charset = "utf8mb4";

// DSN (Data Source Name)
$dsn = "mysql:host=$db_host;port=$db_port;dbname=$db_name;charset=$charset";

// ตัวเลือกการกำหนดค่า PDO (Options)
$options = [
    // ให้โยน Exception ทันทีที่เกิดข้อผิดพลาดในการ Query
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    // คืนค่าผลลัพธ์ในรูปแบบ Associative Array เป็นค่าเริ่มต้น (['name' => '...'])
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    // ปิดการจำลอง Prepared Statement เพื่อความปลอดภัยสูงสุด
    PDO::ATTR_EMULATE_PREPARES   => false,
];

try {
    // สร้าง Object การเชื่อมต่อ PDO
    $pdo = new PDO($dsn, $db_user, $db_pass, $options);
} catch (PDOException $e) {
    // บันทึก Log ลงระบบ และแสดงข้อความที่ไม่เปิดเผยรหัสผ่าน
    error_log("Database Connection Error: " . $e->getMessage());
    die("❌ ไม่สามารถเชื่อมต่อฐานข้อมูลได้ กรุณาลองใหม่อีกครั้งในภายหลัง");
}
?>
```

---

## 4. ตัวอย่างการใช้งาน CRUD ด้วย PDO Prepared Statements

### 4.1 Create: การเพิ่มข้อมูล (`INSERT`)
```php
<?php
require_once "db.php";

$name  = "Wireless Gaming Headset";
$price = 1890.00;
$stock = 15;

// ใช้ Named Parameters (:name, :price, :stock)
$sql = "INSERT INTO products (name, price, stock) VALUES (:name, :price, :stock)";

$stmt = $pdo->prepare($sql);
$stmt->execute([
    ':name'  => $name,
    ':price' => $price,
    ':stock' => $stock
]);

// ดึง ID ของแถวที่เพิ่งถูกเพิ่มเข้าไป
$lastId = $pdo->lastInsertId();
echo "เพิ่มข้อมูลสำเร็จ! รหัสสินค้าคือ: " . $lastId;
?>
```

---

### 4.2 Read: การดึงข้อมูลมาแสดงผล (`SELECT`)

#### กรณีที่ 1: ดึงข้อมูลหลายแถว (`fetchAll`)
```php
<?php
require_once "db.php";

$minPrice = 1000;

// ค้นหาสินค้าที่มีราคามากกว่า $minPrice
$sql = "SELECT id, name, price, stock FROM products WHERE price >= :min_price ORDER BY price DESC";
$stmt = $pdo->prepare($sql);
$stmt->execute([':min_price' => $minPrice]);

// ดึงข้อมูลทั้งหมดเป็น Array
$products = $stmt->fetchAll();

foreach ($products as $item) {
    echo "สินค้า: {$item['name']} - ราคา: " . number_format($item['price']) . " บาท<br>";
}
?>
```

#### กรณีที่ 2: ดึงข้อมูลเพียงแถวเดียว (`fetch`)
```php
<?php
require_once "db.php";

$id = 1;

$sql = "SELECT * FROM products WHERE id = :id LIMIT 1";
$stmt = $pdo->prepare($sql);
$stmt->execute([':id' => $id]);

// ดึงเพียงแถวเดียว
$product = $stmt->fetch();

if ($product) {
    echo "พบสินค้า: " . htmlspecialchars($product['name']);
} else {
    echo "ไม่พบสินค้ารหัสนี้";
}
?>
```

---

### 4.3 Update: การแก้ไขข้อมูล (`UPDATE`)
```php
<?php
require_once "db.php";

$id       = 1;
$newPrice = 1750.00;
$newStock = 20;

$sql = "UPDATE products SET price = :price, stock = :stock WHERE id = :id";
$stmt = $pdo->prepare($sql);
$stmt->execute([
    ':price' => $newPrice,
    ':stock' => $newStock,
    ':id'    => $id
]);

// ตรวจสอบจำนวนแถวที่ได้รับผลกระทบจากการอัปเดต
$affectedRows = $stmt->rowCount();
echo "อัปเดตสำเร็จ มีข้อมูลถูกเปลี่ยนแปลง: {$affectedRows} แถว";
?>
```

---

### 4.4 Delete: การลบข้อมูล (`DELETE`)
```php
<?php
require_once "db.php";

$id = 2;

$sql = "DELETE FROM products WHERE id = :id";
$stmt = $pdo->prepare($sql);
$stmt->execute([':id' => $id]);

if ($stmt->rowCount() > 0) {
    echo "ลบสินค้าสำเร็จเรียบร้อย";
} else {
    echo "ไม่พบสินค้าที่ต้องการลบ";
}
?>
```

---

## 5. ตารางสรุป Method สำคัญของ PDO

| เมธอด | คำอธิบายการทำงาน | ตัวอย่าง |
| :--- | :--- | :--- |
| `$pdo->prepare($sql)` | เตรียมคำสั่ง SQL และคืนค่าเป็น `PDOStatement` | `$stmt = $pdo->prepare($sql);` |
| `$stmt->execute([...])` | รันคำสั่ง SQL พร้อมส่ง Array ตัวแปรเข้าแทนที่พารามิเตอร์ | `$stmt->execute([':id' => $id]);` |
| `$stmt->fetch()` | ดึงข้อมูลออกมา **1 แถว** (คืนค่าเป็น `false` หากหมด/ไม่พบ) | `$row = $stmt->fetch();` |
| `$stmt->fetchAll()` | ดึงข้อมูลออกมา **ทั้งหมด** เก็บเป็น 2D Array | `$rows = $stmt->fetchAll();` |
| `$stmt->rowCount()` | คืนค่าจำนวนแถวที่ถูกเพิ่ม/แก้/ลบ หรือจำนวนแถวที่ Query ได้ | `if ($stmt->rowCount() > 0) ...` |
| `$pdo->lastInsertId()` | คืนค่า Primary Key (ID) ล่าสุดจากคำสั่ง `INSERT` | `$newId = $pdo->lastInsertId();` |

---

## 📝 แบบฝึกหัดท้ายบทที่ 10

1. **โจทย์ที่ 1 (Database Connection Handler):**  
   จงสร้างไฟล์ `db.php` และทดสอบการเชื่อมต่อไปยังฐานข้อมูล `shop_db` หากเชื่อมต่อไม่สำเร็จให้แสดงหน้าแจ้งเตือนที่เป็นมิตรต่อผู้ใช้งาน
2. **โจทย์ที่ 2 (Search with Prepared Statement):**  
   จงเขียนคำสั่งค้นหาสินค้าด้วยคำค้นหา `$keyword` โดยใช้คำสั่ง `LIKE` ร่วมกับ Prepared Statement เช่น:
   ```php
   $sql = "SELECT * FROM products WHERE name LIKE :keyword";
   $stmt->execute([':keyword' => '%' . $keyword . '%']);
   ```
3. **โจทย์ที่ 3 (Pagination Counter):**  
   จงเขียนคำสั่ง `SELECT COUNT(*) FROM products` โดยใช้ PDO เพื่อคำนวณหาจำนวนแถวของสินค้าทั้งหมดในระบบ
