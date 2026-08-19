# บทที่ 05: ฟังก์ชัน (Functions) และการจัดโครงสร้างโค้ดแบบโมดูลาร์ (Modular Code)

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจหลักการทำงานและการสร้างฟังก์ชัน (User-defined Functions) เพื่อลดความซ้ำซ้อนของโค้ด (DRY: Don't Repeat Yourself)
> 2. ใช้งาน Type Hinting และ Return Type Declarations ตามมาตรฐาน PHP 7/8
> 3. เข้าใจขอบเขตของตัวแปร (Variable Scope: Local vs Global)
> 4. เข้าใจความแตกต่างและการเลือกใช้ `include`, `require`, `include_once`, `require_once`
> 5. สามารถแยกโครงสร้างไฟล์เว็บเพจ (Header, Navbar, Footer, Helpers) ออกเป็นชิ้นส่วนที่นำกลับมาใช้ใหม่ได้ (Reusable Components)

---

## 1. ฟังก์ชัน (Functions) คืออะไร?

**ฟังก์ชัน (Function)** คือ บล็อกของชุดคำสั่งที่ถูกตั้งชื่อไว้ เพื่อทำงานเฉพาะอย่างใดอย่างหนึ่ง และสามารถถูกเรียกใช้งานซ้ำๆ (Reusable) ได้ตลอดเวลาโดยไม่ต้องเขียนโค้ดเดิมซ้ำ

### ประโยชน์ของฟังก์ชัน
- **ลดความซ้ำซ้อน (DRY: Don't Repeat Yourself):** เขียนครั้งเดียว เรียกใช้ได้ทุกที่
- **บำรุงรักษาง่าย (Maintainability):** หากต้องการแก้ไขสูตรคำนวณ แก้ที่จุดเดียว มีผลทั่วทั้งระบบ
- **โค้ดอ่านง่ายและเป็นระเบียบ (Readability):** แยกงานใหญ่ๆ ออกเป็นงานย่อยๆ ที่ตั้งชื่อสื่อความหมาย

---

## 2. การสร้างและเรียกใช้งานฟังก์ชันพื้นฐาน

### 2.1 ฟังก์ชันแบบไม่มีการรับค่าและคืนค่า
```php
<?php
function sayHello() {
    echo "สวัสดีครับ ยินดีต้อนรับสู่เว็บไซต์ของเรา!<br>";
}

// การเรียกใช้งาน (Calling function)
sayHello();
sayHello();
?>
```

### 2.2 ฟังก์ชันแบบรับพารามิเตอร์ (Parameters) และคืนค่า (Return Value)
```php
<?php
// ฟังก์ชันคำนวณราคาสินค้ารวมภาษีมูลค่าเพิ่ม (VAT 7%)
function calculateVat($price, $vatRate = 7) {
    $vatAmount = $price * ($vatRate / 100);
    $total = $price + $vatAmount;
    return $total; // ส่งผลลัพธ์กลับไปยังจุดที่เรียกใช้
}

// การรับผลลัพธ์ใส่ตัวแปร
$netPrice = calculateVat(1000);
echo "ราคารวมภาษี: " . number_format($netPrice, 2) . " บาท<br>"; // 1,070.00 บาท

// สามารถเปลี่ยนค่า VAT ได้ผ่าน default argument
$customVat = calculateVat(1000, 10);
echo "ราคารวมภาษี 10%: " . number_format($customVat, 2) . " บาท<br>"; // 1,100.00 บาท
?>
```

---

## 3. Type Declarations ใน PHP ยุคใหม่ (PHP 7/8+)

PHP ยุคปัจจุบันรองรับการระบุชนิดข้อมูลของ Parameter และ Return Type อย่างชัดเจน ซึ่งช่วยลดข้อผิดพลาด (Bugs) ในระบบได้อย่างมีประสิทธิภาพ

```php
<?php
declare(strict_types=1); // เปิดโหมดตรวจสอบชนิดข้อมูลอย่างเคร่งครัด (ใส่ไว้บรรทัดแรกสุดของไฟล์)

function formatThaiDate(string $dateString): string {
    $thaiMonths = [
        "", "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน", "พฤษภาคม", "มิถุนายน",
        "กรกฎาคม", "สิงหาคม", "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
    ];

    $timestamp = strtotime($dateString);
    $day   = date("j", $timestamp);
    $month = $thaiMonths[(int)date("n", $timestamp)];
    $year  = (int)date("Y", $timestamp) + 543; // แปลง ค.ศ. เป็น พ.ศ.

    return "$day $month $year";
}

echo formatThaiDate("2026-08-20"); // แสดงผล: 20 สิงหาคม 2569
?>
```

---

## 4. ขอบเขตของตัวแปร (Variable Scope)

PHP มีการแบ่งขอบเขตของตัวแปรอย่างเข้มงวดระหว่าง **ภายนอกฟังก์ชัน (Global Scope)** และ **ภายในฟังก์ชัน (Local Scope)**

```php
<?php
$websiteName = "MyCoolShop.com"; // ตัวแปร Global

function showSiteName() {
    // บรรทัดนี้จะ Error หรือมองไม่เห็น $websiteName ถ้าไม่ประกาศ global
    global $websiteName; 
    echo "ชื่อเว็บไซต์: " . $websiteName . "<br>";
}

showSiteName();
```

> [!WARNING]
> **ข้อควรระวังเกี่ยวกับการใช้ `global`:**  
> ในการเขียนโปรแกรมที่ดี ควรหลีกเลี่ยงการใช้คำสั่ง `global $var;` ภายในฟังก์ชัน เพราะทำให้ยากต่อการ Debug ทางเลือกที่ดีกว่าคือการ **ส่งค่าผ่าน Parameter** และ **ส่งผลลัพธ์ออกทาง `return`**

---

## 5. การแบ่งไฟล์และการดึงไฟล์มาใช้งาน (Modular Code)

ในการพัฒนาเว็บไซต์ขนาดใหญ่ เราจะไม่เขียนโค้ดทั้งหมดลงในไฟล์เดียว แต่จะแยกออกเป็นชิ้นส่วน (Modules/Components)

PHP มีคำสั่งสำหรับดึงไฟล์อื่นเข้ามาทำงานร่วมกัน 4 คำสั่ง:

| คำสั่ง | พฤติกรรมเมื่อ **หาไฟล์ไม่เจอ** | พฤติกรรมเมื่อ **เรียกไฟล์ซ้ำ** | คำแนะนำในการใช้งาน |
| :--- | :--- | :--- | :--- |
| `include 'file.php'` | แจ้งเตือน Warning แต่ **โปรแกรมยังทำงานต่อ** | โหลดไฟล์ซ้ำอีกรอบ | ใช้กับไฟล์เสริมที่ไม่กระทบโครงสร้างหลัก |
| `require 'file.php'` | แจ้งเตือน Fatal Error และ **โปรแกรมหยุดทำงานทันที** | โหลดไฟล์ซ้ำอีกรอบ | ใช้กับไฟล์สำคัญ เช่น การเชื่อมต่อ DB, คอนฟิก |
| `include_once 'file.php'` | แจ้งเตือน Warning แต่โปรแกรมทำงานต่อ | โหลดเพียง **ครั้งเดียว** ข้ามการโหลดซ้ำ | ใช้กับไฟล์ template เสริม |
| `require_once 'file.php'` | แจ้งเตือน Fatal Error และโปรแกรมหยุดทันที | โหลดเพียง **ครั้งเดียว** ข้ามการโหลดซ้ำ | **แนะนำสูงสุด (Best Practice)** สำหรับ Helper, Config, Database |

---

## 6. โครงสร้างโปรเจกต์แบบแบ่งชิ้นส่วน (Modular Website Example)

ลองมาดูตัวอย่างการจัดระเบียบไฟล์ของเว็บไซต์มาตรฐาน:

```text
my_website/
├── includes/
│   ├── header.php    (แท็ก <head>, CSS, โลโก้)
│   ├── navbar.php    (เมนูนำทาง)
│   ├── footer.php    (ส่วนท้ายเว็บ, ปิด </body>)
│   └── helpers.php   (ฟังก์ชันตัวช่วยต่างๆ)
├── index.php         (หน้าหลัก)
├── about.php         (หน้าเกี่ยวกับเรา)
└── contact.php       (หน้าติดต่อเรา)
```

### ไฟล์ที่ 1: `includes/helpers.php` (รวมฟังก์ชันตัวช่วย)
```php
<?php
// ฟังก์ชันตัดข้อความให้สั้นลง
function excerpt(string $text, int $limit = 100): string {
    if (mb_strlen($text) <= $limit) {
        return $text;
    }
    return mb_substr($text, 0, $limit) . "...";
}

// ฟังก์ชันแปลงตัวเลขเป็นสกุลเงินบาท
function formatMoney(float $amount): string {
    return "฿" . number_format($amount, 2);
}
?>
```

### ไฟล์ที่ 2: `includes/header.php` (โครงสร้างส่วนบน)
```php
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $pageTitle ?? "PHP Web Application" ?></title>
    <!-- ใช้ Bootstrap 5 CSS สำหรับตกแต่งความสวยงาม -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
```

### ไฟล์ที่ 3: `includes/navbar.php` (เมนูนำทาง)
```php
<nav class="navbar navbar-expand-lg navbar-dark bg-primary mb-4 shadow-sm">
    <div class="container">
        <a class="navbar-brand fw-bold" href="index.php">🚀 MyShop</a>
        <div class="collapse navbar-collapse">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item"><a class="nav-link" href="index.php">หน้าหลัก</a></li>
                <li class="nav-item"><a class="nav-link" href="about.php">เกี่ยวกับเรา</a></li>
                <li class="nav-item"><a class="nav-link" href="contact.php">ติดต่อเรา</a></li>
            </ul>
        </div>
    </div>
</nav>
```

### ไฟล์ที่ 4: `includes/footer.php` (ส่วนท้าย)
```php
<footer class="bg-dark text-white text-center py-3 mt-5">
    <div class="container">
        <p class="mb-0">&copy; <?= date("Y") ?> MyShop System. All rights reserved.</p>
    </div>
</footer>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### ไฟล์ที่ 5: `index.php` (หน้าเนื้อหาหลักที่ประกอบร่าง)
```php
<?php
// 1. เรียกใช้ Helpers
require_once "includes/helpers.php";

// 2. กำหนด Title ประจำหน้า
$pageTitle = "หน้าแรก - ยินดีต้อนรับสู่ MyShop";

// 3. ดึง Header และ Navbar
require_once "includes/header.php";
require_once "includes/navbar.php";
?>

<div class="container">
    <div class="p-5 mb-4 bg-white rounded-3 shadow-sm">
        <h1 class="display-5 fw-bold text-primary">ยินดีต้อนรับสู่ร้านค้าออนไลน์</h1>
        <p class="col-md-8 fs-4">บทความตัวอย่าง: <?= excerpt("PHP เป็นภาษาสำหรับสร้าง Dynamic Website ที่ได้รับความนิยมสูงสุดในโลก และง่ายต่อการเริ่มต้นเรียนรู้", 40) ?></p>
        <p class="badge bg-success fs-6">ราคาเริ่มต้นเพียง <?= formatMoney(299.50) ?></p>
    </div>
</div>

<?php
// 4. ดึง Footer
require_once "includes/footer.php";
?>
```

---

## 📝 แบบฝึกหัดท้ายบทที่ 05

1. **โจทย์ที่ 1 (Custom Function with Type Hinting):**  
   จงเขียนฟังก์ชันชื่อ `calculateGrade(float $score): string` ซึ่งรับคะแนนสอบเข้ามา แล้วส่งค่าเกรดกลับเป็น String (A: 80+, B: 70-79, C: 60-69, D: 50-59, F: ต่ำกว่า 50)
2. **โจทย์ที่ 2 (Helper Function):**  
   จงสร้างฟังก์ชันชื่อ `getDiscountPrice(float $originalPrice, float $percentDiscount): float` เพื่อคำนวณและคืนค่าราคาหลังหักส่วนลด
3. **โจทย์ที่ 3 (Modular Architecture):**  
   จงสร้างโครงสร้างโฟลเดอร์แยก `header.php`, `navbar.php`, `footer.php` และสร้างหน้า `about.php` ที่ดึงไฟล์ส่วนประกอบเหล่านี้มาแสดงผล พร้อมแสดงข้อมูลประวัติของตนเอง
