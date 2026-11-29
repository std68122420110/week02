<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>Web Form</title>
</head>
<body>

<h2 style="text-align:center;">แบบสอบถาม</h2>
<hr>

<form>
<table align="center" width="600" bgcolor="#f5ead7" cellpadding="8">
    <tr>
        <td colspan="2"><b>ข้อมูลผู้ตอบแบบสอบถาม</b></td>
    </tr>

    <tr>
        <td>ชื่อ-นามสกุล</td>
        <td><input type="text" name="fullname"></td>
    </tr>

    <tr>
        <td>รหัสนักศึกษา</td>
        <td><input type="text" name="studentid"></td>
    </tr>

    <tr>
        <td>เพศ</td>
        <td>
            <input type="radio" name="gender" value="ชาย" checked> ชาย
            <input type="radio" name="gender" value="หญิง"> หญิง
        </td>
    </tr>

    <tr>
        <td>สังกัดคณะ</td>
        <td>
            <select name="faculty" size="8">
                <option>วิทยาศาสตร์</option>
                <option>วิทยาการคอมพิวเตอร์</option>
                <option>ครุศาสตร์</option>
                <option>บริหารธุรกิจและการจัดการ</option>
                <option>มนุษยศาสตร์</option>
                <option>เทคโนโลยีอุตสาหกรรม</option>
                <option>เกษตรศาสตร์</option>
                <option>พยาบาลศาสตร์</option>
                <option>สาธารณสุขศาสตร์</option>
                <option>แพทยศาสตร์</option>
            </select>
        </td>
    </tr>

    <tr>
        <td colspan="2"><b>แม่สีที่ชื่นชอบ</b></td>
    </tr>
    <tr>
        <td colspan="2">
            <input type="checkbox" name="color" value="แดง"> สีแดง
            <input type="checkbox" name="color" value="เขียว"> สีเขียว
            <input type="checkbox" name="color" value="น้ำเงิน"> สีน้ำเงิน
        </td>
    </tr>

    <tr>
        <td colspan="2"><b>ผลไม้ที่ชื่นชอบ</b></td>
    </tr>
    <tr>
        <td colspan="2">
            <input type="checkbox" name="fruit" value="มะม่วง"> มะม่วง
            <input type="checkbox" name="fruit" value="น้อยหน่า"> น้อยหน่า
            <input type="checkbox" name="fruit" value="ทุเรียน"> ทุเรียน
            <br>
            <input type="checkbox" name="fruit" value="ลำไย"> ลำไย
            <input type="checkbox" name="fruit" value="ฝรั่ง"> ฝรั่ง
            <input type="checkbox" name="fruit" value="แตงโม"> แตงโม
        </td>
    </tr>

    <tr>
        <td colspan="2"><b>อาหารที่ชื่นชอบ</b></td>
    </tr>
    <tr>
        <td colspan="2">
            <input type="checkbox" name="food" value="ส้มตำ"> ส้มตำ
            <input type="checkbox" name="food" value="ไข่เจียว"> ไข่เจียว
            <input type="checkbox" name="food" value="แกงข่าไก่"> แกงข่าไก่
            <br>
            <input type="checkbox" name="food" value="แกงเขียวหวาน"> แกงเขียวหวาน
            <input type="checkbox" name="food" value="ผัดไทย"> ผัดไทย
            <input type="checkbox" name="food" value="ราดหน้าหมี่กรอบ"> ราดหน้าหมี่กรอบ
        </td>
    </tr>

    <tr>
        <td colspan="2" align="center">
            <input type="submit" value="บันทึก">
        </td>
    </tr>
</table>
</form>

</body>
</html> 
