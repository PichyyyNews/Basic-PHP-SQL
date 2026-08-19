# บทที่ 06: การรับ-ส่งข้อมูลผ่านฟอร์ม (Form Handling) และการตรวจสอบข้อมูล (Validation)

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจความแตกต่างระหว่างการส่งข้อมูลแบบ **HTTP GET** และ **HTTP POST** อย่างลึกซึ้ง
> 2. รู้วิธีรับค่าจาก Form Controls ทุกประเภท (Text, Radio, Checkbox, Dropdown/Select, Textarea)
> 3. รู้วิธีทำความสะอาดข้อมูล (Data Sanitization) และป้องกันช่องโหว่ **XSS (Cross-Site Scripting)** ด้วย `htmlspecialchars()`
> 4. รู้วิธีตรวจสอบความถูกต้องของข้อมูล (Data Validation) เช่น ช่องว่าง, อีเมล, ตัวเลข, ความยาวตัวอักษร
> 5. สร้างฟอร์มแบบ **Sticky Form** (คงค่าเดิมที่ผู้ใช้เคยกรอกไว้เมื่อเกิด Error) พร้อมแสดงข้อความเตือนอย่างสวยงาม

---

## 1. เปรียบเทียบ `$_GET` vs `$_POST`

การสื่อสารระหว่างเว็บเบราว์เซอร์กับเซิร์ฟเวอร์ในการส่งฟอร์ม มี 2 วิธีหลัก:

| คุณสมบัติ | HTTP GET (`$_GET`) | HTTP POST (`$_POST`) |
| :--- | :--- | :--- |
| **ตำแหน่งข้อมูล** | แนบไปกับ URL หลังเครื่องหมาย `?` (Query String)<br>เช่น `search.php?keyword=php&page=1` | บรรจุอยู่ใน Body ของ HTTP Request (ไม่แสดงบน URL) |
| **ความจุข้อมูล** | จำกัด (ประมาณ 2,048 ตัวอักษร ขึ้นอยู่กับ Browser) | ส่งได้ปริมาณมาก (ขึ้นอยู่กับคอนฟิก `post_max_size`) |
| **การ Bookmark/แชร์ URL** | ทำได้ บันทึก URL พร้อมค่าค้นหาได้ | ไม่สามารถทำได้ |
| **ความปลอดภัย** | **ห้ามใช้กับข้อมูลลับ** (รหัสผ่านจะโผล่บน URL/History) | ปลอดภัยสำหรับข้อมูลสำคัญ เช่น รหัสผ่าน, ข้อมูลส่วนตัว |
| **จุดประสงค์ที่เหมาะสม** | ค้นหาข้อมูล (Search), ตัวกรอง (Filter), เปลี่ยนหน้า (Pagination) | สมัครสมาชิก, Login, เพิ่ม/แก้ไข/ลบข้อมูล, การสั่งซื้อ |

---

## 2. การรับค่าจาก Form Controls ประเภทต่างๆ

```php
<?php
// ตรวจสอบว่ามีการ Submit ฟอร์มด้วย Method POST หรือไม่
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    // 1. Text / Email / Password / Textarea
    $fullname = trim($_POST['fullname'] ?? '');
    $bio      = trim($_POST['bio'] ?? '');

    // 2. Radio Button (เลือกได้ 1 ค่า)
    $gender   = $_POST['gender'] ?? 'Not specified';

    // 3. Select Dropdown (เลือก 1 ค่า)
    $country  = $_POST['country'] ?? '';

    // 4. Checkbox (เลือกได้หลายค่า - ต้องใส่ name="skills[]" ใน HTML)
    $skills   = $_POST['skills'] ?? []; // จะได้เป็น Array
}
?>
```

---

## 3. ความปลอดภัย: ป้องกัน XSS (Cross-Site Scripting)

> [!CAUTION]
> **กฎเหล็กด้านความปลอดภัยของ Web Developer:**  
> **"Never trust user input"** (ห้ามเชื่อใจข้อมูลที่ผู้ใช้กรอกเด็ดขาด)

หากผู้ใช้กรอกข้อความที่เป็นแท็ก JavaScript เช่น:
`<script>alert('โดนแฮกแล้ว!');</script>`
แล้วเราสั่ง `echo $_POST['name'];` บนหน้าเว็บตรงๆ สคริปต์นี้จะถูกรันในเบราว์เซอร์ของผู้เข้าชมทุกคน

### วิธีป้องกัน:
ใช้ฟังก์ชัน `htmlspecialchars()` ทุกครั้งก่อนนำข้อมูลออกไปแสดงผลใน HTML

```php
<?php
// การทำความสะอาดข้อมูลพื้นฐาน (Sanitize function)
function cleanInput($data) {
    $data = trim($data);            // ตัดช่องว่างหัว-ท้าย
    $data = stripslashes($data);    // ตัด Backslash (\) ที่ไม่จำเป็น
    $data = htmlspecialchars($data, ENT_QUOTES, 'UTF-8'); // แปลง <, >, ", ' เป็น HTML Entities
    return $data;
}
?>
```

---

## 4. การตรวจสอบความถูกต้องของข้อมูล (Data Validation)

การตรวจสอบว่าข้อมูลที่ส่งมาถูกต้องตามกฎหรือไม่:

```php
<?php
$errors = [];

// 1. ตรวจสอบค่าว่าง (Required field)
if (empty($_POST['username'])) {
    $errors['username'] = "กรุณากรอกชื่อผู้ใช้";
} elseif (mb_strlen($_POST['username']) < 4 || mb_strlen($_POST['username']) > 20) {
    $errors['username'] = "ชื่อผู้ใช้ต้องมีความยาวระหว่าง 4 - 20 ตัวอักษร";
}

// 2. ตรวจสอบรูปแบบอีเมล (Email format)
if (empty($_POST['email'])) {
    $errors['email'] = "กรุณากรอกอีเมล";
} elseif (!filter_var($_POST['email'], FILTER_VALIDATE_EMAIL)) {
    $errors['email'] = "รูปแบบอีเมลไม่ถูกต้อง";
}

// 3. ตรวจสอบตัวเลข (Age / Price)
if (!isset($_POST['age']) || !filter_var($_POST['age'], FILTER_VALIDATE_INT, ["options" => ["min_range" => 1, "max_range" => 120]])) {
    $errors['age'] = "อายุต้องเป็นตัวเลขจำนวนเต็มระหว่าง 1 - 120 ปี";
}
?>
```

---

## 5. เวิร์กช็อปตัวอย่างจริง: แบบฟอร์มลงทะเบียนสมาชิกสมบูรณ์แบบ (Sticky Form)

ไฟล์ตัวอย่างนี้จะรวมการทำงานทุกอย่างไว้ในไฟล์เดียวอย่างเป็นมืออาชีพ:

```php
<?php
// ตัวแปรเก็บค่าเริ่มต้น
$fullname = "";
$email    = "";
$age      = "";
$gender   = "";
$skills   = [];
$errors   = [];
$successMessage = "";

// เมื่อมีการส่งข้อมูลแบบ POST
if ($_SERVER["REQUEST_METHOD"] === "POST") {

    // รับค่าและตัดช่องว่าง
    $fullname = trim($_POST['fullname'] ?? '');
    $email    = trim($_POST['email'] ?? '');
    $age      = trim($_POST['age'] ?? '');
    $gender   = $_POST['gender'] ?? '';
    $skills   = $_POST['skills'] ?? [];

    // --- เริ่มการตรวจสอบข้อมูล (Validation) ---
    if (empty($fullname)) {
        $errors['fullname'] = "กรุณาระบุชื่อ-นามสกุล";
    } elseif (mb_strlen($fullname) < 3) {
        $errors['fullname'] = "ชื่อ-นามสกุลต้องมีความยาวอย่างน้อย 3 ตัวอักษร";
    }

    if (empty($email)) {
        $errors['email'] = "กรุณาระบุอีเมล";
    } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = "รูปแบบอีเมลไม่ถูกต้อง ตัวอย่าง: user@example.com";
    }

    if (empty($age)) {
        $errors['age'] = "กรุณาระบุอายุ";
    } elseif (!filter_var($age, FILTER_VALIDATE_INT, ["options" => ["min_range" => 15, "max_range" => 100]])) {
        $errors['age'] = "อายุต้องเป็นตัวเลขระหว่าง 15 - 100 ปี";
    }

    if (empty($gender)) {
        $errors['gender'] = "กรุณาเลือกเพศ";
    }

    if (empty($skills)) {
        $errors['skills'] = "กรุณาเลือกทักษะอย่างน้อย 1 อย่าง";
    }

    // หากไม่มี Error เลย ถือว่าข้อมูลถูกต้องทั้งหมด
    if (empty($errors)) {
        $successMessage = "🎉 ลงทะเบียนสำเร็จ! ยินดีต้อนรับคุณ " . htmlspecialchars($fullname);
        // เคลียร์ค่าในฟอร์ม
        $fullname = $email = $age = $gender = "";
        $skills = [];
    }
}
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>แบบฟอร์มลงทะเบียนสมาชิก</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light py-5">

<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-7">
            <div class="card shadow-sm border-0">
                <div class="card-header bg-primary text-white py-3">
                    <h4 class="mb-0 fw-bold">📝 แบบฟอร์มลงทะเบียนสมาชิก</h4>
                </div>
                <div class="card-body p-4">

                    <!-- แสดงข้อความเมื่อสำเร็จ -->
                    <?php if (!empty($successMessage)): ?>
                        <div class="alert alert-success alert-dismissible fade show" role="alert">
                            <?= $successMessage ?>
                            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                        </div>
                    <?php endif; ?>

                    <form action="<?= htmlspecialchars($_SERVER['PHP_SELF']) ?>" method="POST" novalidate>
                        
                        <!-- ชื่อ-นามสกุล -->
                        <div class="mb-3">
                            <label class="form-label fw-semibold">ชื่อ-นามสกุล <span class="text-danger">*</span></label>
                            <input type="text" 
                                   name="fullname" 
                                   class="form-control <?= isset($errors['fullname']) ? 'is-invalid' : '' ?>" 
                                   value="<?= htmlspecialchars($fullname) ?>"
                                   placeholder="เช่น สมชาย ใจดี">
                            <?php if (isset($errors['fullname'])): ?>
                                <div class="invalid-feedback"><?= $errors['fullname'] ?></div>
                            <?php endif; ?>
                        </div>

                        <!-- อีเมล -->
                        <div class="mb-3">
                            <label class="form-label fw-semibold">อีเมล <span class="text-danger">*</span></label>
                            <input type="email" 
                                   name="email" 
                                   class="form-control <?= isset($errors['email']) ? 'is-invalid' : '' ?>" 
                                   value="<?= htmlspecialchars($email) ?>"
                                   placeholder="name@example.com">
                            <?php if (isset($errors['email'])): ?>
                                <div class="invalid-feedback"><?= $errors['email'] ?></div>
                            <?php endif; ?>
                        </div>

                        <!-- อายุ -->
                        <div class="mb-3">
                            <label class="form-label fw-semibold">อายุ (ปี) <span class="text-danger">*</span></label>
                            <input type="number" 
                                   name="age" 
                                   class="form-control <?= isset($errors['age']) ? 'is-invalid' : '' ?>" 
                                   value="<?= htmlspecialchars($age) ?>"
                                   placeholder="15 - 100">
                            <?php if (isset($errors['age'])): ?>
                                <div class="invalid-feedback"><?= $errors['age'] ?></div>
                            <?php endif; ?>
                        </div>

                        <!-- เพศ (Radio) -->
                        <div class="mb-3">
                            <label class="form-label fw-semibold d-block">เพศ <span class="text-danger">*</span></label>
                            <div class="form-check form-check-inline">
                                <input class="form-check-input" type="radio" name="gender" id="gender_m" value="male" <?= $gender === 'male' ? 'checked' : '' ?>>
                                <label class="form-check-label" for="gender_m">ชาย</label>
                            </div>
                            <div class="form-check form-check-inline">
                                <input class="form-check-input" type="radio" name="gender" id="gender_f" value="female" <?= $gender === 'female' ? 'checked' : '' ?>>
                                <label class="form-check-label" for="gender_f">หญิง</label>
                            </div>
                            <div class="form-check form-check-inline">
                                <input class="form-check-input" type="radio" name="gender" id="gender_o" value="other" <?= $gender === 'other' ? 'checked' : '' ?>>
                                <label class="form-check-label" for="gender_o">อื่นๆ / ไม่ระบุ</label>
                            </div>
                            <?php if (isset($errors['gender'])): ?>
                                <div class="text-danger small mt-1"><?= $errors['gender'] ?></div>
                            <?php endif; ?>
                        </div>

                        <!-- ทักษะ (Checkbox) -->
                        <div class="mb-4">
                            <label class="form-label fw-semibold d-block">ทักษะที่สนใจ <span class="text-danger">*</span></label>
                            <?php
                            $availableSkills = ["HTML & CSS", "JavaScript", "PHP & MySQL", "Laravel"];
                            foreach ($availableSkills as $item):
                            ?>
                                <div class="form-check form-check-inline">
                                    <input class="form-check-input" type="checkbox" name="skills[]" value="<?= $item ?>" 
                                           <?= in_array($item, $skills) ? 'checked' : '' ?>>
                                    <label class="form-check-label"><?= $item ?></label>
                                </div>
                            <?php endforeach; ?>
                            <?php if (isset($errors['skills'])): ?>
                                <div class="text-danger small mt-1"><?= $errors['skills'] ?></div>
                            <?php endif; ?>
                        </div>

                        <!-- ปุ่มส่งข้อมูล -->
                        <div class="d-grid">
                            <button type="submit" class="btn btn-primary btn-lg">ลงทะเบียน</button>
                        </div>

                    </form>
                </div>
            </div>
        </div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

## 📝 แบบฝึกหัดท้ายบทที่ 06

1. **โจทย์ที่ 1 (Search Box with GET):**  
   จงสร้างฟอร์มค้นหาสินค้าด้วยวิธี `method="GET"` ซึ่งรับคำค้นหา (`keyword`) และประเภทสินค้า (`category` แบบ Dropdown) จากนั้นเมื่อกดปุ่มค้นหา ให้แสดงผลว่า "คุณกำลังค้นหา: ... ในหมวดหมู่: ..."
2. **โจทย์ที่ 2 (Password Confirmation Validator):**  
   จงสร้างแบบฟอร์มเปลี่ยนรหัสผ่าน ประกอบด้วย: รหัสผ่านเดิม, รหัสผ่านใหม่, และยืนยันรหัสผ่านใหม่ โดยมีเงื่อนไขตรวจสอบว่า **รหัสผ่านใหม่ต้องมีความยาวอย่างน้อย 8 ตัวอักษร และรหัสผ่านใหม่กับยืนยันรหัสผ่านต้องตรงกัน 100%**
