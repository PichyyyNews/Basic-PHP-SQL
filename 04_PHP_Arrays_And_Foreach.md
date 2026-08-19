# บทที่ 04: การจัดการตัวแปรชุด (Arrays) และ foreach Loop

> **เป้าหมายการเรียนรู้:**
> 1. เข้าใจโครงสร้างและความแตกต่างของ Array ทั้ง 3 รูปแบบ (Indexed, Associative, Multidimensional)
> 2. สามารถใช้ `foreach` loop ในการวนลูปอ่านค่าจาก Array ได้อย่างคล่องแคล่ว
> 3. สามารถประยุกต์ใช้ฟังก์ชันจัดการ Array ในชีวิตจริง (เช่น `count`, `in_array`, `array_push`, `array_column`)
> 4. รู้วิธีการนำ Array ร่วมกับ HTML Table เพื่อแสดงผลตารางข้อมูลบนหน้าเว็บ

---

## 1. Array คืออะไร และทำไมต้องใช้?

ในบทเรียนก่อนหน้า ตัวแปรธรรมดาสามารถเก็บค่าได้เพียง **1 ค่าต่อ 1 ตัวแปร** เท่านั้น เช่น:
```php
$student1 = "Somchai";
$student2 = "Somsri";
$student3 = "Wichai";
```
หากเรามีนักเรียน 100 คน การสร้างตัวแปร 100 ตัวจะทำให้โค้ดยาวและจัดการยากมาก

**Array (ตัวแปรชุด / อาร์เรย์)** คือ ตัวแปรชนิดพิเศษที่สามารถเก็บข้อมูลได้ **หลายๆ ค่าไว้ในตัวแปรเดียว** โดยมี **ดัชนี (Index หรือ Key)** เป็นตัวระบุตำแหน่งของข้อมูล

---

## 2. ประเภทของ Array ใน PHP

Array ใน PHP แบ่งออกเป็น 3 ประเภทหลัก:
1. **Indexed Array** (อาร์เรย์แบบมีดัชนีเป็นตัวเลข)
2. **Associative Array** (อาร์เรย์แบบจับคู่ คีย์-ค่า / Key-Value)
3. **Multidimensional Array** (อาร์เรย์หลายมิติ หรือ อาร์เรย์ซ้อนอาร์เรย์)

---

### 2.1 Indexed Array (ดัชนีตัวเลข)

เป็น Array ที่ดัชนีเริ่มต้นนับจาก **0** เสมอ

#### การสร้าง Array
```php
<?php
// วิธีที่ 1: ใช้ syntax แบบย่อ [] (แนะนำ นิยมที่สุดใน PHP ยุคใหม่)
$fruits = ["Apple", "Banana", "Orange", "Mango"];

// วิธีที่ 2: ใช้ฟังก์ชัน array() (แบบดั้งเดิม)
$colors = array("Red", "Green", "Blue");

// การเข้าถึงข้อมูลตาม Index
echo $fruits[0]; // แสดงผล: Apple
echo $fruits[2]; // แสดงผล: Orange

// การเพิ่มข้อมูลต่อท้าย
$fruits[] = "Grape"; // จะต่อท้ายที่ index ถัดไป (index 4)

// การแก้ไขข้อมูล
$fruits[1] = "Strawberry"; // เปลี่ยน Banana เป็น Strawberry

// การตรวจสอบโครงสร้างทั้งหมด
echo "<pre>";
print_r($fruits);
echo "</pre>";
?>
```

---

### 2.2 Associative Array (คีย์แบบตั้งชื่อเอง: Key => Value)

เป็น Array ที่ใช้ **ชื่อข้อความ (String)** เป็น Key แทนตัวเลข เหมาะสำหรับการเก็บข้อมูลที่มีความหมายเฉพาะเจาะจง เช่น ข้อมูลของบุคคล สินค้า หรือการตั้งค่า

#### รูปแบบการเขียน
```php
<?php
$user = [
    "id"       => 101,
    "name"     => "Somchai Jaidee",
    "email"    => "somchai@example.com",
    "age"      => 25,
    "is_admin" => true
];

// การเข้าถึงข้อมูลผ่าน Key
echo "ชื่อ: " . $user["name"] . "<br>";
echo "อีเมล: " . $user["email"] . "<br>";

// การเพิ่มคู่ Key-Value ใหม่
$user["phone"] = "081-234-5678";

// การแก้ไขค่าใน Key ที่มีอยู่แล้ว
$user["age"] = 26;

// ตัวอย่างผลลัพธ์
echo "<pre>";
print_r($user);
echo "</pre>";
?>
```

---

### 2.3 Multidimensional Array (อาร์เรย์หลายมิติ)

คือ Array ที่มีสมาชิกข้างในเป็น Array อีกชั้นหนึ่ง นิยมใช้จำลองข้อมูลจากฐานข้อมูล (Database) ที่มีลักษณะเป็นตาราง (Rows & Columns)

#### ตัวอย่าง: รายการสินค้า
```php
<?php
$products = [
    [
        "id"    => 1,
        "name"  => "Laptop Gaming",
        "price" => 35000,
        "stock" => 5
    ],
    [
        "id"    => 2,
        "name"  => "Wireless Mouse",
        "price" => 750,
        "stock" => 20
    ],
    [
        "id"    => 3,
        "name"  => "Mechanical Keyboard",
        "price" => 2400,
        "stock" => 12
    ]
];

// การเข้าถึงข้อมูล: $array[แถว][คีย์]
echo $products[0]["name"];  // แสดงผล: Laptop Gaming
echo $products[1]["price"]; // แสดงผล: 750
?>
```

---

## 3. การวนลูปข้อมูล Array ด้วย `foreach` Loop

`foreach` เป็น Loop ที่ถูกออกแบบมาเพื่อทำงานกับ Array โดยเฉพาะ สะดวก ปลอดภัย และไม่ต้องกังวลเรื่องขนาดของ Array

### 3.1 วนลูปอ่านเฉพาะค่า (Value Only)
```php
<?php
$colors = ["Red", "Green", "Blue", "Yellow"];

foreach ($colors as $color) {
    echo "สี: $color <br>";
}
?>
```

### 3.2 วนลูปอ่านทั้ง Key และ Value (`$key => $value`)
```php
<?php
$student = [
    "code"  => "STD-6001",
    "name"  => "Supaporn",
    "major" => "Computer Science",
    "gpa"   => 3.75
];

foreach ($student as $key => $val) {
    echo "<strong>" . ucfirst($key) . ":</strong> " . $val . "<br>";
}
?>
```

---

## 4. ฟังก์ชันจัดการ Array ที่พบบ่อยในการทำเว็บ

PHP มีฟังก์ชันจัดการ Array ในตัว (Built-in Functions) มากมาย ฟังก์ชันที่จำเป็นต้องรู้มีดังนี้:

| ฟังก์ชัน | หน้าที่ | ตัวอย่างการใช้งาน | ผลลัพธ์ |
| :--- | :--- | :--- | :--- |
| `count($arr)` | นับจำนวนสมาชิก | `count(["A", "B", "C"])` | `3` |
| `in_array($item, $arr)` | ตรวจสอบว่ามีค่านี้อยู่ใน Array ไหม | `in_array("B", ["A", "B"])` | `true` |
| `array_key_exists($key, $arr)` | ตรวจสอบว่ามี Key นี้ไหม | `array_key_exists("name", $user)` | `true` |
| `array_push($arr, $val)` | เพิ่มค่าต่อท้าย (หรือใช้ `$arr[] = $val`) | `array_push($list, "New")` | สมาชิกใหม่ถูกเพิ่ม |
| `array_merge($arr1, $arr2)` | รวม 2 Array เข้าด้วยกัน | `array_merge([1, 2], [3, 4])` | `[1, 2, 3, 4]` |
| `array_column($arr, 'key')` | ดึงค่าเฉพาะคอลัมน์ที่ต้องการจาก 2D Array | `array_column($products, 'name')` | `["Laptop", "Mouse", ...]` |
| `array_sum($arr)` | คำนวณผลรวมตัวเลขใน Array | `array_sum([10, 20, 30])` | `60` |
| `sort($arr)` / `rsort($arr)` | เรียงลำดับค่าน้อย->มาก / มาก->น้อย | `sort($nums)` | สลับตำแหน่งสมาชิก |

### ตัวอย่างการคำนวณและสรุปข้อมูล
```php
<?php
$prices = [150, 300, 450, 120, 80];

$total = array_sum($prices);
$count = count($prices);
$average = $total / $count;

echo "ราคารวม: " . number_format($total, 2) . " บาท<br>";
echo "จำนวนสินค้า: " . $count . " ชิ้น<br>";
echo "ราคาเฉลี่ย: " . number_format($average, 2) . " บาท<br>";
?>
```

---

## 5. ตัวอย่างการประยุกต์ใช้จริง: การแสดงผล Array ในตาราง HTML

นี่คือรูปแบบมาตรฐานที่โปรแกรมเมอร์ PHP ใช้แสดงผลข้อมูลบนหน้าเว็บ:

```php
<?php
// ข้อมูลจำลองที่ได้มาจากฐานข้อมูล
$employees = [
    [
        "id"       => "EMP01",
        "name"     => "สมชาย สายลุย",
        "position" => "Backend Developer",
        "salary"   => 35000,
        "status"   => "Active"
    ],
    [
        "id"       => "EMP02",
        "name"     => "สมหญิง รักงาน",
        "position" => "UI/UX Designer",
        "salary"   => 32000,
        "status"   => "Active"
    ],
    [
        "id"       => "EMP03",
        "name"     => "วิชัย เก่งการค้า",
        "position" => "Marketing Manager",
        "salary"   => 45000,
        "status"   => "On Leave"
    ]
];
?>
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>รายชื่อพนักงาน</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; padding: 20px; }
        table { width: 100%; border-collapse: collapse; margin-top: 15px; }
        th, td { border: 1px solid #ddd; padding: 10px 12px; text-align: left; }
        th { background-color: #007bff; color: white; }
        tr:nth-child(even) { background-color: #f9f9f9; }
        .badge { padding: 4px 8px; border-radius: 4px; font-size: 12px; }
        .badge-active { background-color: #d4edda; color: #155724; }
        .badge-leave { background-color: #fff3cd; color: #856404; }
    </style>
</head>
<body>

    <h2>📋 ตารางข้อมูลพนักงาน</h2>
    <p>จำนวนพนักงานทั้งหมด: <?= count($employees) ?> คน</p>

    <table>
        <thead>
            <tr>
                <th>รหัส</th>
                <th>ชื่อ-นามสกุล</th>
                <th>ตำแหน่ง</th>
                <th>เงินเดือน (บาท)</th>
                <th>สถานะ</th>
            </tr>
        </thead>
        <tbody>
            <?php if (empty($employees)): ?>
                <tr>
                    <td colspan="5" style="text-align: center;">ไม่พบข้อมูลพนักงาน</td>
                </tr>
            <?php else: ?>
                <?php foreach ($employees as $emp): ?>
                    <tr>
                        <td><?= htmlspecialchars($emp['id']) ?></td>
                        <td><?= htmlspecialchars($emp['name']) ?></td>
                        <td><?= htmlspecialchars($emp['position']) ?></td>
                        <td><?= number_format($emp['salary']) ?></td>
                        <td>
                            <?php if ($emp['status'] === 'Active'): ?>
                                <span class="badge badge-active">ทำงานปกติ</span>
                            <?php else: ?>
                                <span class="badge badge-leave">ลาพักงาน</span>
                            <?php endif; ?>
                        </td>
                    </tr>
                <?php endforeach; ?>
            <?php endif; ?>
        </tbody>
    </table>

</body>
</html>
```

> [!TIP]
> **ไวยากรณ์ทางเลือก (Alternative Syntax):**  
> ในโค้ด HTML นิยมใช้ `<?php foreach(...): ?> ... <?php endforeach; ?>` และ `<?php if(...): ?> ... <?php endif; ?>` แทนเครื่องหมายปีกกา `{ }` เพราะช่วยให้อ่านโค้ด HTML ร่วมกับ PHP ได้ง่ายขึ้นมาก

---

## 📝 แบบฝึกหัดท้ายบทที่ 04

1. **โจทย์ที่ 1 (Indexed Array):**  
   จงสร้าง Array เก็บชื่อวิชาเรียน 5 วิชา จากนั้นใช้ `foreach` วนลูปแสดงผลในรูปแบบลิสต์รายการ HTML (`<ol><li>...</li></ol>`)

2. **โจทย์ที่ 2 (Associative Array & คำนวณ):**  
   จงสร้าง Associative Array เก็บราคาสินค้า 4 ชิ้น (เช่น ข้าวมันไก่, ชานม, ก๋วยเตี๋ยว, ส้มตำ) พร้อมเขียนโปรแกรมคำนวณหาราคาสินค้าที่แพงที่สุด และราคาเฉลี่ยของอาหารทั้งหมด

3. **โจทย์ที่ 3 (Multidimensional Array):**  
   จงสร้างตารางข้อมูลนักเรียน 4 คน (ประกอบด้วย: รหัสนักเรียน, ชื่อ, คะแนนสอบวิชา PHP) แล้วใช้ `foreach` แสดงผลบนตาราง โดยมีเงื่อนไขว่า **ถ้านักเรียนได้คะแนนตั้งแต่ 50 คะแนนขึ้นไป ให้แสดงสถานะ "ผ่าน" (ตัวอักษรสีเขียว) หากต่ำกว่า 50 ให้แสดงสถานะ "ตก" (ตัวอักษรสีแดง)**
