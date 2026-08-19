# บทที่ 08: การอัปโหลดไฟล์ (File Uploads) และความปลอดภัย

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจการตั้งค่าฟอร์ม HTML สำหรับอัปโหลดไฟล์ด้วย `enctype="multipart/form-data"`
> 2. เข้าใจโครงสร้างของตัวแปร Superglobal `$_FILES`
> 3. รู้วิธีใช้ฟังก์ชัน `move_uploaded_file()` ในการย้ายไฟล์จาก Temp สู่โฟลเดอร์ปลายทาง
> 4. ปฏิบัติตามมาตรฐานความปลอดภัย (Security Best Practices): การตรวจเช็กขนาด, นามสกุลไฟล์ (Whitelist), MIME Type และการสุ่มเปลี่ยนชื่อไฟล์เพื่อป้องกันการโจมตีเซิร์ฟเวอร์ (Web Shell Upload)

---

## 1. ข้อกำหนดสำคัญของฟอร์มอัปโหลดไฟล์ HTML

การจะอัปโหลดไฟล์ผ่านแบบฟอร์ม HTML ได้ จะต้องมีองค์ประกอบครบทั้ง 3 ข้อ ดังนี้:
1. `method="POST"` (ห้ามใช้ GET เด็ดขาด)
2. `enctype="multipart/form-data"` (ต้องระบุเสมอ มิฉะนั้นเซิร์ฟเวอร์จะได้รับแค่ชื่อไฟล์ แต่ไม่ได้ตัวเนื้อหาของไฟล์)
3. แท็ก `<input type="file" name="my_file">`

```html
<form action="upload.php" method="POST" enctype="multipart/form-data">
    <label>เลือกรูปภาพ:</label>
    <input type="file" name="avatar" accept="image/png, image/jpeg, image/webp">
    <button type="submit">อัปโหลด</button>
</form>
```

---

## 2. โครงสร้างของ Superglobal `$_FILES`

เมื่อมีการอัปโหลดไฟล์ PHP จะเก็บข้อมูลของไฟล์ไว้ใน `$_FILES['input_name']` ในรูปแบบ Associative Array:

| คีย์ | คำอธิบาย | ตัวอย่างค่า |
| :--- | :--- | :--- |
| `['name']` | ชื่อไฟล์ดั้งเดิมจากเครื่องผู้ใช้ | `"my_photo.jpg"` |
| `['full_path']` | เส้นทางเต็มที่ส่งมาจากเบราว์เซอร์ (PHP 8.1+) | `"my_photo.jpg"` |
| `['type']` | MIME type ที่เบราว์เซอร์แจ้งมา (เชื่อถือไม่ได้ 100%) | `"image/jpeg"` |
| `['tmp_name']` | ที่อยู่ชั่วคราวของไฟล์ที่เซิร์ฟเวอร์พักไว้ก่อนย้าย | `"/tmp/php7a8B9c"` |
| `['error']` | รหัสสถานะข้อผิดพลาด (0 = สำเร็จ) | `UPLOAD_ERR_OK` (ค่า 0) |
| `['size']` | ขนาดของไฟล์ในหน่วยไบต์ (Bytes) | `204800` (ประมาณ 200 KB) |

---

## 3. รหัสข้อผิดพลาดของ `$_FILES['file']['error']`

| รหัส | ค่าคงที่ | ความหมาย |
| :---: | :--- | :--- |
| **0** | `UPLOAD_ERR_OK` | อัปโหลดสำเร็จสมบูรณ์ ไม่มีข้อผิดพลาด |
| **1** | `UPLOAD_ERR_INI_SIZE` | ไฟล์มีขนาดเกินกว่าค่า `upload_max_filesize` ใน php.ini |
| **2** | `UPLOAD_ERR_FORM_SIZE` | ไฟล์มีขนาดเกินกว่าค่า `MAX_FILE_SIZE` ที่กำหนดใน HTML |
| **3** | `UPLOAD_ERR_PARTIAL` | ไฟล์ถูกอัปโหลดมาเพียงบางส่วน (เน็ตหลุด/ส่งไม่ครบ) |
| **4** | `UPLOAD_ERR_NO_FILE` | ไม่ได้เลือกไฟล์ใดๆ เข้ามา |

---

## 4. มาตรการความปลอดภัยสูงสุดในการอัปโหลดไฟล์ (Security Checklist)

> [!CAUTION]
> **ความเสี่ยงร้ายแรงที่สุดของ File Upload:**  
> หากแฮกเกอร์สามารถอัปโหลดไฟล์สคริปต์ PHP (เช่น `backdoor.php`) ขึ้นไปบนเซิร์ฟเวอร์ของคุณได้ พวกเขาจะสามารถรันคำสั่งควบคุมเซิร์ฟเวอร์ได้ทันที!

### กฎเหล็ก 5 ข้อในการรับมือกับไฟล์อัปโหลด:
1. **ตรวจสอบ Error Code เสมอ** ว่าเท่ากับ `UPLOAD_ERR_OK`
2. **จำกัดขนาดไฟล์ (File Size):** ป้องกันการอัปโหลดไฟล์ขนาดใหญ่เกินไปจนเซิร์ฟเวอร์เต็ม (เช่น ไม่เกิน 2 MB)
3. **ตรวจสอบนามสกุลไฟล์ด้วย Whitelist:** อนุญาตเฉพาะนามสกุลที่ปลอดภัย เช่น `['jpg', 'jpeg', 'png', 'webp']`
4. **ตรวจสอบ MIME Type จริงจากเนื้อไฟล์:** ใช้ `mime_content_type()` หรือ `finfo_open()` แทนการเชื่อ `$_FILES['type']` จากเบราว์เซอร์
5. **เปลี่ยนชื่อไฟล์เสมอ (Unique Filename):** ห้ามใช้ชื่อเดิมของผู้ใช้ เพราะอาจมีช่องโหว่ Path Traversal หรือตั้งชื่อทับไฟล์ระบบ ให้ใช้การสุ่มชื่อ เช่น `uniqid('img_', true) . '.png'`

---

## 5. เวิร์กช็อปตัวอย่างจริง: ระบบอัปโหลดรูปภาพโปรไฟล์แบบปลอดภัย

```php
<?php
$uploadMessage = "";
$messageType   = "";
$uploadedImagePath = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {

    // 1. ตรวจสอบว่ามีการเลือกไฟล์เข้ามาหรือไม่
    if (!isset($_FILES['profile_img']) || $_FILES['profile_img']['error'] === UPLOAD_ERR_NO_FILE) {
        $uploadMessage = "กรุณาเลือกไฟล์รูปภาพก่อนกดอัปโหลด";
        $messageType   = "danger";
    } else {
        $file = $_FILES['profile_img'];

        // 2. ตรวจสอบ Error Code
        if ($file['error'] !== UPLOAD_ERR_OK) {
            $uploadMessage = "เกิดข้อผิดพลาดในการอัปโหลด รหัสข้อผิดพลาด: " . $file['error'];
            $messageType   = "danger";
        } else {
            // 3. กำหนดข้อจำกัด (Constraints)
            $maxFileSize   = 2 * 1024 * 1024; // 2 Megabytes (2 MB)
            $allowedExts   = ['jpg', 'jpeg', 'png', 'webp'];
            $allowedMimes  = ['image/jpeg', 'image/png', 'image/webp'];

            // ดึงนามสกุลไฟล์
            $fileExtension = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));

            // ตรวจสอบ MIME Type จริงจากเนื้อหาไฟล์ใน Temp
            $fileMimeType  = mime_content_type($file['tmp_name']);

            // 4. ตรวจสอบเงื่อนไขความปลอดภัย
            if ($file['size'] > $maxFileSize) {
                $uploadMessage = "ขนาดไฟล์เกินกำหนด! อนุญาตขนาดสูงสุดไม่เกิน 2 MB";
                $messageType   = "danger";
            } elseif (!in_array($fileExtension, $allowedExts)) {
                $uploadMessage = "นามสกุลไฟล์ไม่ถูกต้อง! อนุญาตเฉพาะ: " . implode(', ', $allowedExts);
                $messageType   = "danger";
            } elseif (!in_array($fileMimeType, $allowedMimes)) {
                $uploadMessage = "ประเภทของไฟล์ไม่ถูกต้อง ไม่อนุญาตให้อัปโหลดไฟล์ที่ไม่ใช่รูปภาพ";
                $messageType   = "danger";
            } else {
                // 5. เตรียมโฟลเดอร์สำหรับจัดเก็บ
                $uploadDir = __DIR__ . '/uploads/';
                if (!is_dir($uploadDir)) {
                    mkdir($uploadDir, 0755, true); // สร้างโฟลเดอร์อัตโนมัติหากยังไม่มี
                }

                // 6. สร้างชื่อไฟล์ใหม่แบบสุ่ม ไม่ซ้ำใคร
                $newFileName = 'avatar_' . uniqid('', true) . '.' . $fileExtension;
                $destination = $uploadDir . $newFileName;

                // 7. ย้ายไฟล์จาก Temp สู่โฟลเดอร์จริง
                if (move_uploaded_file($file['tmp_name'], $destination)) {
                    $uploadMessage = "🎉 อัปโหลดรูปภาพสำเร็จเรียบร้อยแล้ว!";
                    $messageType   = "success";
                    $uploadedImagePath = 'uploads/' . $newFileName;
                } else {
                    $uploadMessage = "ไม่สามารถบันทึกไฟล์ได้ กรุณาตรวจสอบสิทธิ์การเขียนโฟลเดอร์ (Permissions)";
                    $messageType   = "danger";
                }
            }
        }
    }
}
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบอัปโหลดรูปภาพ</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light py-5">

<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-6">
            <div class="card shadow-sm border-0">
                <div class="card-header bg-success text-white py-3">
                    <h5 class="mb-0 fw-bold">📷 อัปโหลดรูปภาพโปรไฟล์ (Secure Upload)</h5>
                </div>
                <div class="card-body p-4">

                    <?php if (!empty($uploadMessage)): ?>
                        <div class="alert alert-<?= $messageType ?> alert-dismissible fade show">
                            <?= htmlspecialchars($uploadMessage) ?>
                            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
                        </div>
                    <?php endif; ?>

                    <form action="" method="POST" enctype="multipart/form-data">
                        <div class="mb-3">
                            <label class="form-label fw-semibold">เลือกไฟล์รูปภาพ (JPG, PNG, WEBP ไม่เกิน 2MB)</label>
                            <input type="file" name="profile_img" class="form-control" accept="image/png, image/jpeg, image/webp" required>
                        </div>

                        <button type="submit" class="btn btn-success w-100 py-2 fw-bold">🚀 อัปโหลดรูปภาพ</button>
                    </form>

                    <?php if (!empty($uploadedImagePath)): ?>
                        <hr class="my-4">
                        <div class="text-center">
                            <h6 class="text-muted mb-3">รูปภาพที่อัปโหลดล่าสุด:</h6>
                            <img src="<?= htmlspecialchars($uploadedImagePath) ?>" alt="Uploaded Image" class="img-thumbnail rounded shadow-sm" style="max-height: 250px;">
                            <p class="small text-muted mt-2">Path: <code><?= htmlspecialchars($uploadedImagePath) ?></code></p>
                        </div>
                    <?php endif; ?>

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

## 📝 แบบฝึกหัดท้ายบทที่ 08

1. **โจทย์ที่ 1 (Document Upload System):**  
   จงเขียนระบบอัปโหลดไฟล์เอกสาร (อนุญาตเฉพาะไฟล์ `.pdf` ขนาดไม่เกิน 5 MB) โดยสร้างโฟลเดอร์เก็บแยกไว้ที่ `documents/` และสุ่มชื่อไฟล์เป็น `doc_วันที่_รหัสสุ่ม.pdf`
2. **โจทย์ที่ 2 (Multiple File Upload):**  
   ศึกษาวิธีการอัปโหลดรูปภาพหลายๆ ไฟล์พร้อมกันโดยใช้ `<input type="file" name="gallery[]" multiple>` และเขียนโค้ดลูปวนบันทึกรูปภาพทั้งหมด
