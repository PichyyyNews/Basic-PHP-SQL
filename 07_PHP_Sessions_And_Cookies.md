# บทที่ 07: ระบบ Session และ Cookie (State Management)

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจธรรมชาติของโพรโทคอล HTTP ที่เป็น **Stateless** (ไม่จำสถานะ) และความจำเป็นในการใช้ Session & Cookie
> 2. เปรียบเทียบความแตกต่างระหว่าง **Cookie** (เก็บฝั่ง Client) และ **Session** (เก็บฝั่ง Server)
> 3. สามารถเขียนโค้ดบันทึก, อ่านค่า, และลบค่าของ Cookie และ Session
> 4. ป้องกันช่องโหว่ความปลอดภัย เช่น **Session Hijacking** และ **Session Fixation**
> 5. สามารถสร้าง **ระบบจำลองการ Login / Logout** และ **การป้องกันหน้าเพจ (Route Guard)** ได้อย่างสมบูรณ์

---

## 1. ปัญหาของ HTTP: ทำไมต้องมี Session และ Cookie?

โดยธรรมชาติแล้ว โปรโตคอล **HTTP เป็น Stateless** หมายความว่า ทุกครั้งที่คุณคลิกเปลี่ยนหน้าเว็บ หรือรีเฟรช เซิร์ฟเวอร์จะมองว่าคุณเป็น "คนแปลกหน้าคนใหม่" เสมอ มันจะไม่จำว่าคุณคือใคร หรือคุณเพิ่งล็อกอินไปเมื่อ 5 วินาทีที่แล้ว

เพื่อแก้ปัญหานี้ จึงต้องมีกลไก 2 ชนิด:
1. **Cookie:** กล่องเก็บข้อมูลขนาดเล็กที่เซิร์ฟเวอร์สั่งให้ **เบราว์เซอร์ของฝั่งผู้ใช้ (Client)** เป็นคนบันทึกไว้
2. **Session:** ข้อมูลที่ถูกบันทึกไว้บน **เซิร์ฟเวอร์ (Server)** โดยเซิร์ฟเวอร์จะแจก "กุญแจประจำตัว" (เรียกว่า `PHPSESSID`) ส่งไปเก็บไว้ใน Cookie ของเบราว์เซอร์ เพื่อใช้จับคู่ว่าใครเป็นเจ้าของข้อมูลชุดไหน

---

## 2. เปรียบเทียบ Cookie vs Session

| เกณฑ์เปรียบเทียบ | Cookie 🍪 | Session 🔒 |
| :--- | :--- | :--- |
| **ตำแหน่งที่เก็บ** | เครื่องของผู้ใช้งาน (Client Browser) | เครื่องเซิร์ฟเวอร์ (Server Memory / Files) |
| **ความปลอดภัย** | **ต่ำ** (ผู้ใช้สามารถแก้ไขหรือเปิดดูค่าได้) | **สูง** (ผู้ใช้มองไม่เห็นข้อมูลลับ) |
| **ขนาดความจุ** | จำกัดไม่เกิน 4 KB ต่อ Cookie | ไม่จำกัด (ขึ้นอยู่กับหน่วยความจำของเซิร์ฟเวอร์) |
| **อายุการใช้งาน** | กำหนดวันหมดอายุได้ชัดเจน (เช่น 30 วัน) | หมดอายุทันทีเมื่อปิดเบราว์เซอร์ (หรือเซสชันหมดเวลา) |
| **การใช้งานที่เหมาะสม** | จดจำการตั้งค่าหน้าเว็บ (Dark Mode), ภาษา (Language), Remember Me Token | ข้อมูลการล็อกอิน (User ID), ตะกร้าสินค้า, ยอดเงิน, ข้อมูลส่วนตัว |

---

## 3. การใช้งาน Cookie ใน PHP

### 3.1 การสร้างและตั้งค่า Cookie (`setcookie`)
```php
<?php
// ไวยากรณ์: setcookie(name, value, expire, path, domain, secure, httponly);

// ตัวอย่าง: บันทึกธีม Dark Mode มีอายุ 30 วัน
$cookieName  = "user_theme";
$cookieValue = "dark";
$expireTime  = time() + (86400 * 30); // 86400 วินาที = 1 วัน

// ตั้งค่า Cookie พร้อมเปิดโหมดความปลอดภัย HttpOnly ป้องกัน JavaScript ขโมยค่า
setcookie($cookieName, $cookieValue, [
    'expires'  => $expireTime,
    'path'     => '/',
    'secure'   => false, // ถ้าใช้ HTTPS ให้ตั้งเป็น true
    'httponly' => true,  // ป้องกันการเข้าถึงผ่าน document.cookie ใน JS (ป้องกัน XSS ขโมยคุกกี้)
    'samesite' => 'Lax'
]);
?>
```

### 3.2 การอ่านค่าและการลบ Cookie
```php
<?php
// การอ่านค่าจาก Superglobal $_COOKIE
if (isset($_COOKIE['user_theme'])) {
    echo "ธีมที่คุณเลือกคือ: " . htmlspecialchars($_COOKIE['user_theme']);
} else {
    echo "ใช้ธีมเริ่มต้น (Light Mode)";
}

// การลบ Cookie: ให้ตั้งเวลาหมดอายุย้อนหลังในอดีต (time() - 3600)
setcookie('user_theme', '', time() - 3600, '/');
?>
```

---

## 4. การใช้งาน Session ใน PHP

> [!IMPORTANT]
> **กฎเหล็กของ Session:**  
> ต้องเรียกคำสั่ง `session_start();` ไว้ที่ **บรรทัดบนสุดของไฟล์ PHP เสมอ** ก่อนที่จะมีการส่งแท็ก HTML หรือคำสั่ง `echo` ใดๆ ออกไป

### 4.1 วงจรชีวิตของ Session (Session Lifecycle)
```php
<?php
// 1. เริ่มต้น Session (ต้องอยู่บนสุด)
session_start();

// 2. บันทึกข้อมูลลง Session
$_SESSION['user_id']  = 101;
$_SESSION['username'] = "somchai_dev";
$_SESSION['role']     = "admin";
$_SESSION['is_logged_in'] = true;

// 3. อ่านค่าจาก Session
echo "ยินดีต้อนรับ: " . $_SESSION['username'] . " (สิทธิ์: " . $_SESSION['role'] . ")";

// 4. การลบข้อมูลบางตัว
unset($_SESSION['cart']);

// 5. การทำลาย Session ทั้งหมด (ใช้ตอน Logout)
session_unset();     // ล้างค่าตัวแปร session ทั้งหมด
session_destroy();   // ทำลายไฟล์ session บนเซิร์ฟเวอร์
?>
```

---

## 5. เวิร์กช็อปตัวอย่างจริง: ระบบ Login / Authentication และ Route Guard

ตัวอย่างนี้จำลองการเข้าสู่ระบบแบบแบ่งเป็น 3 ไฟล์ตามหลักการทำงานของเว็บจริง:

### ไฟล์ที่ 1: `login.php` (หน้าฟอร์มเข้าสู่ระบบ)
```php
<?php
session_start();

// หากล็อกอินอยู่แล้ว ให้ข้ามไปยัง Dashboard ทันที
if (isset($_SESSION['is_logged_in']) && $_SESSION['is_logged_in'] === true) {
    header("Location: dashboard.php");
    exit();
}

$error = "";

// ตรวจสอบเมื่อมีการกดปุ่ม Login
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $username = trim($_POST['username'] ?? '');
    $password = trim($_POST['password'] ?? '');

    // จำลองการตรวจสอบชื่อผู้ใช้และรหัสผ่าน (ในชีวิตจริงจะเช็กจาก Database)
    if ($username === "admin" && $password === "123456") {
        
        // ป้องกัน Session Fixation Attack ด้วยการสร้าง ID ใหม่
        session_regenerate_id(true);

        // บันทึกสถานะลง Session
        $_SESSION['is_logged_in'] = true;
        $_SESSION['user'] = [
            'id'       => 1,
            'username' => $username,
            'name'     => "สมชาย แอดมิน",
            'role'     => "Admin"
        ];

        // Flash message แจ้งเตือน
        $_SESSION['flash_message'] = "ยินดีต้อนรับเข้าสู่ระบบ!";

        // เปลี่ยนเส้นทางไปยัง Dashboard
        header("Location: dashboard.php");
        exit();
    } else {
        $error = "ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง!";
    }
}
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>เข้าสู่ระบบ (Login)</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex align-items-center vh-100">

<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-4">
            <div class="card shadow-sm border-0">
                <div class="card-body p-4">
                    <h3 class="text-center mb-4 fw-bold text-primary">🔐 เข้าสู่ระบบ</h3>

                    <?php if (!empty($error)): ?>
                        <div class="alert alert-danger py-2"><?= htmlspecialchars($error) ?></div>
                    <?php endif; ?>

                    <form method="POST">
                        <div class="mb-3">
                            <label class="form-label">ชื่อผู้ใช้ (User: admin)</label>
                            <input type="text" name="username" class="form-control" required autofocus>
                        </div>
                        <div class="mb-3">
                            <label class="form-label">รหัสผ่าน (Pass: 123456)</label>
                            <input type="password" name="password" class="form-control" required>
                        </div>
                        <button type="submit" class="btn btn-primary w-100 py-2">เข้าสู่ระบบ</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>

</body>
</html>
```

### ไฟล์ที่ 2: `dashboard.php` (หน้าสงวนสิทธิ์ - ตรวจสอบ Session Guard)
```php
<?php
session_start();

// 🛡️ Route Guard: ถ้ายังไม่ล็อกอิน ให้เตะกลับไปหน้า login.php ทันที
if (!isset($_SESSION['is_logged_in']) || $_SESSION['is_logged_in'] !== true) {
    header("Location: login.php");
    exit();
}

$user = $_SESSION['user'];
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>Dashboard ผู้ดูแลระบบ</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<nav class="navbar navbar-dark bg-dark">
    <div class="container">
        <span class="navbar-brand mb-0 h1">📊 My Admin Panel</span>
        <div>
            <span class="text-white me-3">ผู้ใช้งาน: <strong><?= htmlspecialchars($user['name']) ?></strong> (<?= $user['role'] ?>)</span>
            <a href="logout.php" class="btn btn-outline-danger btn-sm">ออกจากระบบ</a>
        </div>
    </div>
</nav>

<div class="container mt-4">
    <?php if (isset($_SESSION['flash_message'])): ?>
        <div class="alert alert-success alert-dismissible fade show">
            <?= $_SESSION['flash_message'] ?>
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
        <?php unset($_SESSION['flash_message']); // ล้างข้อความหลังจากแสดงผลแล้ว (Flash message pattern) ?>
    <?php endif; ?>

    <div class="card p-4 shadow-sm border-0">
        <h3>🎉 ยินดีต้อนรับเข้าสู่ระบบจัดการข้อมูล</h3>
        <p>หน้านี้ได้รับการปกป้องด้วย PHP Session เฉพาะผู้ที่ผ่านการยืนยันตัวตนแล้วเท่านั้นจึงจะสามารถมองเห็นหน้านี้ได้</p>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### ไฟล์ที่ 3: `logout.php` (ออกจากระบบและทำลาย Session)
```php
<?php
session_start();

// ล้างค่าตัวแปร session ทั้งหมด
$_SESSION = [];

// ลบคุกกี้ session ID ในเบราว์เซอร์
if (ini_get("session.use_cookies")) {
    $params = session_get_cookie_params();
    setcookie(session_name(), '', time() - 42000,
        $params["path"], $params["domain"],
        $params["secure"], $params["httponly"]
    );
}

// ทำลาย session บนเซิร์ฟเวอร์
session_destroy();

// ส่งผู้ใช้กลับไปยังหน้า Login
header("Location: login.php");
exit();
?>
```

---

## 📝 แบบฝึกหัดท้ายบทที่ 07

1. **โจทย์ที่ 1 (Hit Counter with Session):**  
   จงสร้างหน้าเว็บนับจำนวนครั้งที่ผู้ใช้รีเฟรชหน้าเว็บใน Session ปัจจุบัน (เช่น "คุณเปิดหน้านี้แล้ว 4 ครั้งในเซสชันนี้") พร้อมปุ่ม Reset เพื่อเริ่มนับ 1 ใหม่
2. **โจทย์ที่ 2 (Remember Me / Theme Preference):**  
   จงสร้างระบบจำค่าธีมเว็บไซต์ (Light / Dark Mode) โดยใช้ **Cookie** ที่มีอายุ 7 วัน เมื่อผู้ใช้เปิดเข้ามาใหม่ ให้หน้าเว็บคงธีมเดิมที่เคยเลือกไว้เสมอ
