# บทที่ 11: โครงงานสร้างระบบ Web CRUD สมบูรณ์แบบ (Full CRUD Web Application)

> **เป้าหมายการเรียนรู้:**
> 1. นำความรู้ตั้งแต่บทที่ 01 ถึง 10 มาบูรณาการสร้างเว็บแอปพลิเคชันจัดการข้อมูลสินค้า (Product Management System)
> 2. ออกแบบโครงสร้างโปรเจกต์ที่เป็นระบบ แยกส่วนเชื่อมต่อฐานข้อมูล, Template Header/Footer และส่วนประมวลผล
> 3. ทำงานกับระบบ **CRUD** ครบทั้ง 4 ด้าน:
>    - **C (Create):** เพิ่มสินค้าใหม่พร้อมอัปโหลดรูปภาพ
>    - **R (Read):** แสดงรายการสินค้าในตาราง พร้อมระบบค้นหา (Search) และสรุปยอด
>    - **U (Update):** แก้ไขข้อมูลสินค้า พร้อมสลับ/อัปเดตรูปภาพใหม่
>    - **D (Delete):** ลบสินค้าออกจากฐานข้อมูล และลบไฟล์รูปภาพออกจากเซิร์ฟเวอร์
> 4. ผสานความปลอดภัยรอบด้าน: ป้องกัน **SQL Injection (PDO)**, **XSS (`htmlspecialchars`)**, และตรวจสอบไฟล์อัปโหลด

---

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

ให้สร้างโฟลเดอร์โปรเจกต์ไว้ใน `htdocs` ของ XAMPP เช่น `C:/xampp/htdocs/crud_shop/`

```text
crud_shop/
├── config/
│   └── db.php           # ไฟล์เชื่อมต่อฐานข้อมูล PDO
├── includes/
│   ├── header.php       # ส่วนหัวเว็บ (Navbar, Bootstrap 5, FontAwesome)
│   └── footer.php       # ส่วนท้ายเว็บ (Footer, JavaScript)
├── uploads/             # โฟลเดอร์เก็บไฟล์รูปภาพที่อัปโหลด
├── database.sql         # สคริปต์สร้างฐานข้อมูลและตาราง
├── index.php            # หน้าแสดงรายการสินค้าทั้งหมด (Read & Search)
├── create.php           # หน้าฟอร์มเพิ่มสินค้าใหม่ (Create)
├── edit.php             # หน้าฟอร์มแก้ไขข้อมูลสินค้า (Update)
└── delete.php           # สคริปต์ประมวลผลการลบสินค้า (Delete)
```

---

## 💾 ขั้นตอนที่ 1: เตรียมฐานข้อมูล (`database.sql`)

เปิด **phpMyAdmin** (`http://localhost/phpmyadmin`) แล้วนำโค้ด SQL ด้านล่างไปรัน:

```sql
CREATE DATABASE IF NOT EXISTS `crud_shop_db`
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

USE `crud_shop_db`;

CREATE TABLE IF NOT EXISTS `products` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(200) NOT NULL,
    `category` VARCHAR(100) NOT NULL,
    `price` DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    `stock` INT NOT NULL DEFAULT 0,
    `description` TEXT NULL,
    `image` VARCHAR(255) NULL,
    `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP,
    `updated_at` DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ข้อมูลตัวอย่างเริ่มต้น
INSERT INTO `products` (`name`, `category`, `price`, `stock`, `description`) VALUES
('Logitech MX Master 3S', 'อุปกรณ์เสริม', 3590.00, 15, 'เมาส์ไร้สายเพื่อการทำงานระดับมืออาชีพ เสียงคลิกเงียบ'),
('Keychron K2 V2 Wireless', 'คีย์บอร์ด', 3890.00, 8, 'Mechanical Keyboard ไร้สายรองรับทั้ง Mac และ Windows'),
('Dell UltraSharp 27 4K', 'หน้าจอคอมพิวเตอร์', 18900.00, 5, 'หน้าจอความละเอียด 4K สีสันเที่ยงตรงสำหรับงานกราฟิก');
```

---

## 🔌 ขั้นตอนที่ 2: ไฟล์เชื่อมต่อฐานข้อมูล (`config/db.php`)

```php
<?php
// config/db.php
$db_host = "localhost";
$db_name = "crud_shop_db";
$db_user = "root";
$db_pass = "";
$db_port = 3306;
$charset = "utf8mb4";

$dsn = "mysql:host=$db_host;port=$db_port;dbname=$db_name;charset=$charset";
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
];

try {
    $pdo = new PDO($dsn, $db_user, $db_pass, $options);
} catch (PDOException $e) {
    die("❌ เกิดข้อผิดพลาดในการเชื่อมต่อฐานข้อมูล: " . $e->getMessage());
}
?>
```

---

## 🎨 ขั้นตอนที่ 3: Template ส่วนกลาง (`includes/header.php` และ `includes/footer.php`)

### `includes/header.php`
```php
<?php
// เริ่ม Session ทุกหน้าเพื่อใช้งาน Flash Messages
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $pageTitle ?? "ระบบจัดการสินค้า" ?></title>
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Bootstrap Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
</head>
<body class="bg-light">

<nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm mb-4">
    <div class="container">
        <a class="navbar-brand fw-bold" href="index.php">
            <i class="bi bi-box-seam-fill me-2"></i>ระบบคลังสินค้า (CRUD Shop)
        </a>
        <div class="ms-auto">
            <a href="create.php" class="btn btn-light btn-sm fw-bold">
                <i class="bi bi-plus-circle-fill me-1 text-primary"></i>เพิ่มสินค้าใหม่
            </a>
        </div>
    </div>
</nav>

<div class="container mb-5">
    <!-- Flash Messages แจ้งเตือน -->
    <?php if (isset($_SESSION['success'])): ?>
        <div class="alert alert-success alert-dismissible fade show" role="alert">
            <i class="bi bi-check-circle-fill me-2"></i><?= htmlspecialchars($_SESSION['success']) ?>
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
        <?php unset($_SESSION['success']); ?>
    <?php endif; ?>

    <?php if (isset($_SESSION['error'])): ?>
        <div class="alert alert-danger alert-dismissible fade show" role="alert">
            <i class="bi bi-exclamation-triangle-fill me-2"></i><?= htmlspecialchars($_SESSION['error']) ?>
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
        <?php unset($_SESSION['error']); ?>
    <?php endif; ?>
```

### `includes/footer.php`
```php
</div> <!-- ปิด container จาก header.php -->

<footer class="bg-white text-center text-muted py-3 border-top mt-auto">
    <div class="container">
        <p class="mb-0 small">&copy; <?= date("Y") ?> CRUD Shop System - พัฒนาด้วย PHP PDO & Bootstrap 5</p>
    </div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

## 📋 ขั้นตอนที่ 4: หน้าแสดงรายการสินค้าและค้นหา (`index.php` - Read)

```php
<?php
// index.php
require_once "config/db.php";

$pageTitle = "รายการสินค้าทั้งหมด";
require_once "includes/header.php";

// รับค่าคำค้นหา (ถ้ามี)
$search = trim($_GET['search'] ?? '');

// สร้างคำสั่ง SQL สำหรับดึงข้อมูลและค้นหา
if (!empty($search)) {
    $sql = "SELECT * FROM products WHERE name LIKE :search OR category LIKE :search ORDER BY id DESC";
    $stmt = $pdo->prepare($sql);
    $stmt->execute([':search' => '%' . $search . '%']);
} else {
    $sql = "SELECT * FROM products ORDER BY id DESC";
    $stmt = $pdo->query($sql);
}

$products = $stmt->fetchAll();
?>

<div class="card shadow-sm border-0">
    <div class="card-body p-4">
        
        <!-- แถบค้นหาและปุ่มสร้าง -->
        <div class="row align-items-center mb-4">
            <div class="col-md-6">
                <h4 class="fw-bold mb-0 text-secondary">
                    <i class="bi bi-list-ul me-2"></i>รายการสินค้าในระบบ 
                    <span class="badge bg-primary rounded-pill"><?= count($products) ?> รายการ</span>
                </h4>
            </div>
            <div class="col-md-6">
                <form action="index.php" method="GET" class="d-flex mt-3 mt-md-0">
                    <input type="text" name="search" class="form-control me-2" placeholder="ค้นหาชื่อสินค้า หรือหมวดหมู่..." value="<?= htmlspecialchars($search) ?>">
                    <button type="submit" class="btn btn-outline-primary"><i class="bi bi-search"></i></button>
                    <?php if (!empty($search)): ?>
                        <a href="index.php" class="btn btn-outline-secondary ms-2">ล้างค่า</a>
                    <?php endif; ?>
                </form>
            </div>
        </div>

        <!-- ตารางแสดงผล -->
        <div class="table-responsive">
            <table class="table table-hover align-middle">
                <thead class="table-light">
                    <tr>
                        <th style="width: 80px;">รูปภาพ</th>
                        <th>ชื่อสินค้า</th>
                        <th>หมวดหมู่</th>
                        <th>ราคา (บาท)</th>
                        <th>คงเหลือ</th>
                        <th>วันที่เพิ่ม</th>
                        <th class="text-center" style="width: 150px;">จัดการ</th>
                    </tr>
                </thead>
                <tbody>
                    <?php if (empty($products)): ?>
                        <tr>
                            <td colspan="7" class="text-center py-4 text-muted">
                                <i class="bi bi-inbox fs-1 d-block mb-2"></i>
                                ไม่พบข้อมูลสินค้าในระบบ
                            </td>
                        </tr>
                    <?php else: ?>
                        <?php foreach ($products as $row): ?>
                            <tr>
                                <td>
                                    <?php if (!empty($row['image']) && file_exists(__DIR__ . '/uploads/' . $row['image'])): ?>
                                        <img src="uploads/<?= htmlspecialchars($row['image']) ?>" class="rounded" width="50" height="50" style="object-fit: cover;">
                                    <?php else: ?>
                                        <div class="bg-secondary-subtle text-secondary rounded d-flex align-items-center justify-content-center" style="width: 50px; height: 50px;">
                                            <i class="bi bi-image"></i>
                                        </div>
                                    <?php endif; ?>
                                </td>
                                <td>
                                    <div class="fw-bold"><?= htmlspecialchars($row['name']) ?></div>
                                    <small class="text-muted"><?= htmlspecialchars(mb_strimwidth($row['description'] ?? '', 0, 50, '...')) ?></small>
                                </td>
                                <td><span class="badge bg-info-subtle text-info-emphasis"><?= htmlspecialchars($row['category']) ?></span></td>
                                <td class="fw-bold text-success">฿<?= number_format($row['price'], 2) ?></td>
                                <td>
                                    <?php if ($row['stock'] > 10): ?>
                                        <span class="badge bg-success-subtle text-success"><?= $row['stock'] ?> ชิ้น</span>
                                    <?php elseif ($row['stock'] > 0): ?>
                                        <span class="badge bg-warning-subtle text-warning-emphasis">ใกล้หมด (<?= $row['stock'] ?>)</span>
                                    <?php else: ?>
                                        <span class="badge bg-danger-subtle text-danger">สินค้าหมด</span>
                                    <?php endif; ?>
                                </td>
                                <td class="small text-muted"><?= date('d/m/Y', strtotime($row['created_at'])) ?></td>
                                <td class="text-center">
                                    <a href="edit.php?id=<?= $row['id'] ?>" class="btn btn-outline-warning btn-sm me-1" title="แก้ไข">
                                        <i class="bi bi-pencil-square"></i>
                                    </a>
                                    <a href="delete.php?id=<?= $row['id'] ?>" class="btn btn-outline-danger btn-sm" title="ลบ" onclick="return confirm('⚠️ คุณแน่ใจหรือไม่ว่าต้องการลบสินค้านี้? ข้อมูลจะไม่สามารถกู้คืนได้!');">
                                        <i class="bi bi-trash"></i>
                                    </a>
                                </td>
                            </tr>
                        <?php endforeach; ?>
                    <?php endif; ?>
                </tbody>
            </table>
        </div>

    </div>
</div>

<?php require_once "includes/footer.php"; ?>
```

---

## ➕ ขั้นตอนที่ 5: หน้าเพิ่มสินค้าใหม่ (`create.php` - Create)

```php
<?php
// create.php
require_once "config/db.php";

$name        = "";
$category    = "";
$price       = "";
$stock       = "";
$description = "";
$errors      = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $name        = trim($_POST['name'] ?? '');
    $category    = trim($_POST['category'] ?? '');
    $price       = trim($_POST['price'] ?? '');
    $stock       = trim($_POST['stock'] ?? '');
    $description = trim($_POST['description'] ?? '');

    // Validation
    if (empty($name)) {
        $errors['name'] = "กรุณากรอกชื่อสินค้า";
    }
    if (empty($category)) {
        $errors['category'] = "กรุณาเลือกหรือระบุหมวดหมู่สินค้า";
    }
    if ($price === '' || !is_numeric($price) || $price < 0) {
        $errors['price'] = "ราคาสินค้าต้องเป็นตัวเลขที่มากกว่าหรือเท่ากับ 0";
    }
    if ($stock === '' || !filter_var($stock, FILTER_VALIDATE_INT, ["options" => ["min_range" => 0]])) {
        $errors['stock'] = "จำนวนสต็อกต้องเป็นตัวเลขจำนวนเต็มตั้งแต่ 0 ขึ้นไป";
    }

    // จัดการอัปโหลดรูปภาพ (ถ้ามี)
    $imageName = null;
    if (isset($_FILES['image']) && $_FILES['image']['error'] === UPLOAD_ERR_OK) {
        $file = $_FILES['image'];
        $allowedExts = ['jpg', 'jpeg', 'png', 'webp'];
        $ext = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));

        if (!in_array($ext, $allowedExts)) {
            $errors['image'] = "อนุญาตเฉพาะไฟล์รูปภาพ (JPG, PNG, WEBP) เท่านั้น";
        } elseif ($file['size'] > 2 * 1024 * 1024) {
            $errors['image'] = "ขนาดรูปภาพต้องไม่เกิน 2 MB";
        } else {
            $imageName = 'prod_' . uniqid('', true) . '.' . $ext;
            $uploadDir = __DIR__ . '/uploads/';
            if (!is_dir($uploadDir)) {
                mkdir($uploadDir, 0755, true);
            }
            move_uploaded_file($file['tmp_name'], $uploadDir . $imageName);
        }
    }

    // หากไม่มีข้อผิดพลาด ให้บันทึกลง Database ด้วย PDO
    if (empty($errors)) {
        $sql = "INSERT INTO products (name, category, price, stock, description, image) 
                VALUES (:name, :category, :price, :stock, :description, :image)";
        $stmt = $pdo->prepare($sql);
        $stmt->execute([
            ':name'        => $name,
            ':category'    => $category,
            ':price'       => $price,
            ':stock'       => $stock,
            ':description' => $description,
            ':image'       => $imageName
        ]);

        $_SESSION['success'] = "🎉 เพิ่มสินค้า '$name' เรียบร้อยแล้ว!";
        header("Location: index.php");
        exit();
    }
}

$pageTitle = "เพิ่มสินค้าใหม่";
require_once "includes/header.php";
?>

<div class="row justify-content-center">
    <div class="col-md-8">
        <div class="card shadow-sm border-0">
            <div class="card-header bg-white py-3">
                <h5 class="mb-0 fw-bold text-primary"><i class="bi bi-plus-circle me-2"></i>ฟอร์มเพิ่มสินค้าใหม่</h5>
            </div>
            <div class="card-body p-4">
                <form action="create.php" method="POST" enctype="multipart/form-data">
                    
                    <div class="mb-3">
                        <label class="form-label fw-semibold">ชื่อสินค้า <span class="text-danger">*</span></label>
                        <input type="text" name="name" class="form-control <?= isset($errors['name']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($name) ?>">
                        <?php if (isset($errors['name'])): ?><div class="invalid-feedback"><?= $errors['name'] ?></div><?php endif; ?>
                    </div>

                    <div class="row mb-3">
                        <div class="col-md-6">
                            <label class="form-label fw-semibold">หมวดหมู่ <span class="text-danger">*</span></label>
                            <select name="category" class="form-select <?= isset($errors['category']) ? 'is-invalid' : '' ?>">
                                <option value="">-- เลือกหมวดหมู่ --</option>
                                <option value="อุปกรณ์คอมพิวเตอร์" <?= $category === 'อุปกรณ์คอมพิวเตอร์' ? 'selected' : '' ?>>อุปกรณ์คอมพิวเตอร์</option>
                                <option value="อุปกรณ์เสริม" <?= $category === 'อุปกรณ์เสริม' ? 'selected' : '' ?>>อุปกรณ์เสริม</option>
                                <option value="คีย์บอร์ด" <?= $category === 'คีย์บอร์ด' ? 'selected' : '' ?>>คีย์บอร์ด</option>
                                <option value="หน้าจอคอมพิวเตอร์" <?= $category === 'หน้าจอคอมพิวเตอร์' ? 'selected' : '' ?>>หน้าจอคอมพิวเตอร์</option>
                            </select>
                            <?php if (isset($errors['category'])): ?><div class="invalid-feedback"><?= $errors['category'] ?></div><?php endif; ?>
                        </div>
                        <div class="col-md-3">
                            <label class="form-label fw-semibold">ราคา (บาท) <span class="text-danger">*</span></label>
                            <input type="number" step="0.01" name="price" class="form-control <?= isset($errors['price']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($price) ?>">
                            <?php if (isset($errors['price'])): ?><div class="invalid-feedback"><?= $errors['price'] ?></div><?php endif; ?>
                        </div>
                        <div class="col-md-3">
                            <label class="form-label fw-semibold">สต็อก (ชิ้น) <span class="text-danger">*</span></label>
                            <input type="number" name="stock" class="form-control <?= isset($errors['stock']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($stock) ?>">
                            <?php if (isset($errors['stock'])): ?><div class="invalid-feedback"><?= $errors['stock'] ?></div><?php endif; ?>
                        </div>
                    </div>

                    <div class="mb-3">
                        <label class="form-label fw-semibold">รายละเอียดสินค้า</label>
                        <textarea name="description" rows="3" class="form-control"><?= htmlspecialchars($description) ?></textarea>
                    </div>

                    <div class="mb-4">
                        <label class="form-label fw-semibold">รูปภาพสินค้า (JPG, PNG, WEBP ไม่เกิน 2MB)</label>
                        <input type="file" name="image" class="form-control <?= isset($errors['image']) ? 'is-invalid' : '' ?>" accept="image/*">
                        <?php if (isset($errors['image'])): ?><div class="invalid-feedback"><?= $errors['image'] ?></div><?php endif; ?>
                    </div>

                    <div class="d-flex justify-content-between">
                        <a href="index.php" class="btn btn-secondary">ย้อนกลับ</a>
                        <button type="submit" class="btn btn-primary px-4 fw-bold">💾 บันทึกสินค้า</button>
                    </div>

                </form>
            </div>
        </div>
    </div>
</div>

<?php require_once "includes/footer.php"; ?>
```

---

## ✏️ ขั้นตอนที่ 6: หน้าแก้ไขข้อมูลสินค้า (`edit.php` - Update)

```php
<?php
// edit.php
require_once "config/db.php";

$id = filter_var($_GET['id'] ?? null, FILTER_VALIDATE_INT);

if (!$id) {
    $_SESSION['error'] = "ไม่พบรหัสสินค้าที่ต้องการแก้ไข";
    header("Location: index.php");
    exit();
}

// ดึงข้อมูลเดิมจาก Database
$stmt = $pdo->prepare("SELECT * FROM products WHERE id = :id LIMIT 1");
$stmt->execute([':id' => $id]);
$product = $stmt->fetch();

if (!$product) {
    $_SESSION['error'] = "ไม่พบข้อมูลสินค้าในระบบ";
    header("Location: index.php");
    exit();
}

$name        = $product['name'];
$category    = $product['category'];
$price       = $product['price'];
$stock       = $product['stock'];
$description = $product['description'];
$currentImage = $product['image'];
$errors      = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $name        = trim($_POST['name'] ?? '');
    $category    = trim($_POST['category'] ?? '');
    $price       = trim($_POST['price'] ?? '');
    $stock       = trim($_POST['stock'] ?? '');
    $description = trim($_POST['description'] ?? '');

    // Validation
    if (empty($name)) $errors['name'] = "กรุณากรอกชื่อสินค้า";
    if (empty($category)) $errors['category'] = "กรุณาระบุหมวดหมู่";
    if ($price === '' || !is_numeric($price) || $price < 0) $errors['price'] = "ราคาไม่ถูกต้อง";
    if ($stock === '' || !filter_var($stock, FILTER_VALIDATE_INT, ["options" => ["min_range" => 0]])) $errors['stock'] = "จำนวนสต็อกไม่ถูกต้อง";

    // จัดการเปลี่ยนรูปภาพใหม่ (ถ้ามี)
    $imageName = $currentImage;
    if (isset($_FILES['image']) && $_FILES['image']['error'] === UPLOAD_ERR_OK) {
        $file = $_FILES['image'];
        $allowedExts = ['jpg', 'jpeg', 'png', 'webp'];
        $ext = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));

        if (!in_array($ext, $allowedExts)) {
            $errors['image'] = "นามสกุลไฟล์ไม่ถูกต้อง";
        } elseif ($file['size'] > 2 * 1024 * 1024) {
            $errors['image'] = "ขนาดรูปภาพเกิน 2 MB";
        } else {
            $newImageName = 'prod_' . uniqid('', true) . '.' . $ext;
            $uploadDir = __DIR__ . '/uploads/';

            if (move_uploaded_file($file['tmp_name'], $uploadDir . $newImageName)) {
                // ลบรูปภาพเก่าทิ้งออกจากเซิร์ฟเวอร์
                if (!empty($currentImage) && file_exists($uploadDir . $currentImage)) {
                    unlink($uploadDir . $currentImage);
                }
                $imageName = $newImageName;
            }
        }
    }

    if (empty($errors)) {
        $sql = "UPDATE products 
                SET name = :name, category = :category, price = :price, stock = :stock, description = :description, image = :image 
                WHERE id = :id";
        $stmt = $pdo->prepare($sql);
        $stmt->execute([
            ':name'        => $name,
            ':category'    => $category,
            ':price'       => $price,
            ':stock'       => $stock,
            ':description' => $description,
            ':image'       => $imageName,
            ':id'          => $id
        ]);

        $_SESSION['success'] = "✨ อัปเดตข้อมูลสินค้า '$name' เรียบร้อยแล้ว!";
        header("Location: index.php");
        exit();
    }
}

$pageTitle = "แก้ไขข้อมูลสินค้า";
require_once "includes/header.php";
?>

<div class="row justify-content-center">
    <div class="col-md-8">
        <div class="card shadow-sm border-0">
            <div class="card-header bg-white py-3">
                <h5 class="mb-0 fw-bold text-warning-emphasis"><i class="bi bi-pencil-square me-2"></i>แก้ไขข้อมูลสินค้า: <?= htmlspecialchars($product['name']) ?></h5>
            </div>
            <div class="card-body p-4">
                <form action="edit.php?id=<?= $id ?>" method="POST" enctype="multipart/form-data">
                    
                    <div class="mb-3">
                        <label class="form-label fw-semibold">ชื่อสินค้า <span class="text-danger">*</span></label>
                        <input type="text" name="name" class="form-control <?= isset($errors['name']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($name) ?>">
                        <?php if (isset($errors['name'])): ?><div class="invalid-feedback"><?= $errors['name'] ?></div><?php endif; ?>
                    </div>

                    <div class="row mb-3">
                        <div class="col-md-6">
                            <label class="form-label fw-semibold">หมวดหมู่ <span class="text-danger">*</span></label>
                            <select name="category" class="form-select <?= isset($errors['category']) ? 'is-invalid' : '' ?>">
                                <option value="อุปกรณ์คอมพิวเตอร์" <?= $category === 'อุปกรณ์คอมพิวเตอร์' ? 'selected' : '' ?>>อุปกรณ์คอมพิวเตอร์</option>
                                <option value="อุปกรณ์เสริม" <?= $category === 'อุปกรณ์เสริม' ? 'selected' : '' ?>>อุปกรณ์เสริม</option>
                                <option value="คีย์บอร์ด" <?= $category === 'คีย์บอร์ด' ? 'selected' : '' ?>>คีย์บอร์ด</option>
                                <option value="หน้าจอคอมพิวเตอร์" <?= $category === 'หน้าจอคอมพิวเตอร์' ? 'selected' : '' ?>>หน้าจอคอมพิวเตอร์</option>
                            </select>
                        </div>
                        <div class="col-md-3">
                            <label class="form-label fw-semibold">ราคา (บาท) <span class="text-danger">*</span></label>
                            <input type="number" step="0.01" name="price" class="form-control <?= isset($errors['price']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($price) ?>">
                        </div>
                        <div class="col-md-3">
                            <label class="form-label fw-semibold">สต็อก (ชิ้น) <span class="text-danger">*</span></label>
                            <input type="number" name="stock" class="form-control <?= isset($errors['stock']) ? 'is-invalid' : '' ?>" value="<?= htmlspecialchars($stock) ?>">
                        </div>
                    </div>

                    <div class="mb-3">
                        <label class="form-label fw-semibold">รายละเอียดสินค้า</label>
                        <textarea name="description" rows="3" class="form-control"><?= htmlspecialchars($description) ?></textarea>
                    </div>

                    <div class="mb-4">
                        <label class="form-label fw-semibold">เปลี่ยนรูปภาพสินค้า (เว้นว่างไว้หากไม่ต้องการเปลี่ยน)</label>
                        <?php if (!empty($currentImage) && file_exists(__DIR__ . '/uploads/' . $currentImage)): ?>
                            <div class="mb-2">
                                <img src="uploads/<?= htmlspecialchars($currentImage) ?>" class="img-thumbnail" width="100">
                                <span class="small text-muted ms-2">รูปปัจจุบัน</span>
                            </div>
                        <?php endif; ?>
                        <input type="file" name="image" class="form-control <?= isset($errors['image']) ? 'is-invalid' : '' ?>" accept="image/*">
                    </div>

                    <div class="d-flex justify-content-between">
                        <a href="index.php" class="btn btn-secondary">ยกเลิก</a>
                        <button type="submit" class="btn btn-warning px-4 fw-bold">💾 บันทึกการแก้ไข</button>
                    </div>

                </form>
            </div>
        </div>
    </div>
</div>

<?php require_once "includes/footer.php"; ?>
```

---

## 🗑️ ขั้นตอนที่ 7: การลบสินค้าและรูปภาพ (`delete.php` - Delete)

```php
<?php
// delete.php
require_once "config/db.php";

if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

$id = filter_var($_GET['id'] ?? null, FILTER_VALIDATE_INT);

if (!$id) {
    $_SESSION['error'] = "ไม่พบรหัสสินค้าที่ต้องการลบ";
    header("Location: index.php");
    exit();
}

// 1. ดึงชื่อไฟล์รูปภาพเดิม เพื่อลบไฟล์จริงออกจากเครื่อง
$stmt = $pdo->prepare("SELECT image, name FROM products WHERE id = :id LIMIT 1");
$stmt->execute([':id' => $id]);
$product = $stmt->fetch();

if ($product) {
    // ลบไฟล์รูปภาพออกจากโฟลเดอร์ uploads/
    if (!empty($product['image'])) {
        $filePath = __DIR__ . '/uploads/' . $product['image'];
        if (file_exists($filePath)) {
            unlink($filePath); // ลบไฟล์
        }
    }

    // 2. ลบแถวข้อมูลออกจาก Database ด้วย Prepared Statement
    $deleteStmt = $pdo->prepare("DELETE FROM products WHERE id = :id");
    $deleteStmt->execute([':id' => $id]);

    $_SESSION['success'] = "🗑️ ลบสินค้า '{$product['name']}' ออกจากระบบสำเร็จ!";
} else {
    $_SESSION['error'] = "ไม่พบรายการสินค้าที่ต้องการลบในฐานข้อมูล";
}

header("Location: index.php");
exit();
?>
```

---

## 🚀 ขั้นตอนการทดสอบและรันโปรเจกต์ด้วย XAMPP & phpMyAdmin (ทีละขั้นตอน)

### ขั้นตอนที่ 1: เปิดการทำงานของ Web Server และ Database ใน XAMPP
1. เปิดโปรแกรม **XAMPP Control Panel**
2. กดปุ่ม **`Start`** ที่แถว **Apache** (สังเกตแถบเปลี่ยนเป็นสีเขียว พร้อม Port 80, 443)
3. กดปุ่ม **`Start`** ที่แถว **MySQL** (สังเกตแถบเปลี่ยนเป็นสีเขียว พร้อม Port 3306)

---

### ขั้นตอนที่ 2: นำเข้าฐานข้อมูล (Import Database) ผ่าน phpMyAdmin
1. กดปุ่ม **`Admin`** ที่แถว MySQL ในโปรแกรม XAMPP หรือเปิดเบราว์เซอร์พิมพ์ `http://localhost/phpmyadmin`
2. สร้างฐานข้อมูลใหม่:
   - คลิกเมนู **`Databases`** หรือ **`New`** ที่แถบซ้ายมือ
   - ตั้งชื่อฐานข้อมูลว่า: `crud_shop_db`
   - เลือก Collation เป็น: `utf8mb4_unicode_ci` แล้วกดปุ่ม **`Create`**
3. สร้างตารางและข้อมูลตัวอย่าง:
   - คลิกเลือกฐานข้อมูล `crud_shop_db` จากแถบซ้ายมือ
   - คลิกแท็บ **`SQL`** ด้านบน
   - คัดลอกโค้ดจากหัวข้อ **ขั้นตอนที่ 1 (`database.sql`)** ด้านบนทั้งหมดมาวางในกล่องข้อความ
   - กดปุ่ม **`Go`** (หรือ **ดำเนินการ**) ที่มุมขวาล่าง

---

### ขั้นตอนที่ 3: จัดวางโฟลเดอร์ไฟล์โปรเจกต์ใน `htdocs`
1. ใน XAMPP Control Panel กดปุ่ม **`Explorer`** ด้านขวามือ เพื่อเปิดโฟลเดอร์ติดตั้ง XAMPP
2. ดับเบิลคลิกเข้าไปที่โฟลเดอร์ **`htdocs`** (เส้นทาง: `C:\xampp\htdocs\`)
3. สร้างโฟลเดอร์ชื่อ **`crud_shop`**
4. นำไฟล์ทั้งหมดที่เขียนไว้ (`config/`, `includes/`, `uploads/`, `index.php`, `create.php`, `edit.php`, `delete.php`) มาวางไว้ใน `C:\xampp\htdocs\crud_shop\`

---

### ขั้นตอนที่ 4: เปิดใช้งานและทดสอบระบบบน Web Browser
1. เปิด Google Chrome หรือ Edge แล้วพิมพ์ URL:
   ```text
   http://localhost/crud_shop/index.php
   ```
2. ทดสอบการทำงานครบทั้ง 4 ฟังก์ชัน:
   - 🟢 **Create (เพิ่มสินค้า):** คลิกปุ่ม *"เพิ่มสินค้าใหม่"* กรอกข้อมูลและอัปโหลดรูปภาพ แล้วกดบันทึก
   - 🔵 **Read & Search (ดูและค้นหา):** ตรวจสอบตารางสินค้า และพิมพ์คำค้นหาในช่อง Search
   - 🟡 **Update (แก้ไขสินค้า):** คลิกปุ่มรูปดินสอสีเหลือง เพื่อแก้ไขราคา สต็อก หรือเปลี่ยนรูปภาพ
   - 🔴 **Delete (ลบสินค้า):** คลิกปุ่มรูปถังขยะสีแดง และตรวจสอบว่าข้อมูลและรูปภาพในโฟลเดอร์ `uploads/` ถูกลบออกจริง
3. สามารถสลับหน้าจอไปดูที่ **phpMyAdmin (แท็บ Browse)** เพื่อดูการเปลี่ยนแปลงของแถวข้อมูลในตาราง `products` แบบ Real-time ได้ทันที

---

## 🎓 สรุปภาพรวมและก้าวต่อไปสู่ระดับ Advanced

ยินดีด้วย! คุณได้สำเร็จการเรียนรู้การสร้าง Dynamic Web Application ด้วย **PHP & MySQL (PDO)** ครบวงจร

### หัวข้อแนะนำสำหรับการต่อยอดสู่ระดับมืออาชีพ:
1. **Object-Oriented Programming (OOP) in PHP:** การเขียน Class, Objects, Inheritance, Encapsulation
2. **MVC Architecture:** การแยก Model, View, Controller อย่างเป็นระเบียบ
3. **Modern PHP Frameworks:** ศึกษา **Laravel** Framework ยอดนิยมอันดับ 1 ของโลก
4. **RESTful APIs:** การเขียน PHP ส่งข้อมูลในรูปแบบ JSON เพื่อเชื่อมต่อกับ React, Vue, หรือ Mobile Apps
