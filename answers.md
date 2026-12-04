# Lab L3 · answers.md (TH)

ชื่อ-สกุล: นูรอารีฟี สาอิ
รหัสนักศึกษา: 67117648
ลิงก์ repo: https://github.com/nur-arifee01/Mobile_T3.git

## Q1 · Requirement → โค้ด
เลือก **AC3 (Student ID)**

- **บรรทัดใน `lib/validators.dart` ที่ทำให้ผ่าน AC3:**
  - บรรทัดที่ 13: `final _digits = RegExp(r'^\d+$');` กำหนดรูปแบบตัวเลข 0–9 ล้วน
  - บรรทัดที่ 18 (ใน `validateStudentId`): `if (!_digits.hasMatch(text)) return 'Digits only';` ทำให้กรณีกรอก `"66a2345"` คืนข้อความ `"Digits only"`
  - บรรทัดที่ 19 (ใน `validateStudentId`): `if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';` ทำให้กรณีกรอก `"661234"` (6 หลัก) คืนข้อความ `"Must be 7–10 digits"`
- **Test ที่ตรวจ AC3:**
  - Unit test ใน `test/validators_test.dart`: `'AC3: student ID with a letter is Digits only'` (บรรทัดที่ 22–25) และ `'AC3: 6 and 11 digits are rejected, 7 and 10 are OK'` (บรรทัดที่ 27–32)
  - Widget test ใน `test/register_page_test.dart`: `'AC3: student ID errors'` (บรรทัดที่ 49–57)
  - ตารางทดสอบด้านล่างแถว `AC3` ทั้ง 2 แถว (`"66a2345"` และ `"661234"`)
- **ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้ตรงไหน:**
  1. แก้เงื่อนไขความยาวใน `lib/validators.dart` บรรทัดที่ 19 จาก `if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';` เป็น `if (text.length != 8) return 'Must be 8 digits';` (หรือข้อความ error ตามที่ AC ใหม่กำหนด)
  2. อัปเดต test ใน `test/validators_test.dart` และ `test/register_page_test.dart` ให้ตรวจค่าขอบใหม่คือ 7 หลักและ 9 หลักต้องไม่ผ่าน ส่วน 8 หลักพอดีต้องผ่าน และอัปเดตข้อความ error ที่คาดหวังให้ตรงกัน

## Q2 · Event flow
**ลำดับการทำงานตั้งแต่กด Register จนเห็น SnackBar (ใน `lib/main.dart`):**
1. ผู้ใช้กดปุ่ม `FilledButton` (`Register`, บรรทัดที่ 95–98) → Flutter เรียก callback `onPressed: _register` (บรรทัดที่ 96)
2. ฟังก์ชัน `_register()` (บรรทัดที่ 49–60) เริ่มทำงานและเรียก `_formKey.currentState!.validate()` (บรรทัดที่ 50)
3. `Form` จะเรียก `validator` ของ `TextFormField` ทั้ง 4 ช่อง ได้แก่ `validateName`, `validateStudentId`, `validateEmail`, และ `validateYear` (บรรทัดที่ 74, 80, 86, 92)
   - หากมีช่องใดคืนข้อความ error (ไม่เป็น `null`): `validate()` คืน `false`, `Form` แสดงข้อความสีแดงใต้ช่องที่ผิด และ `_register()` หยุดทันทีด้วย `return;`
   - หากทุกช่องคืน `null`: `validate()` คืน `true` แล้วทำงานต่อ
4. อ่านค่าชื่อและรหัสที่ตัดช่องว่างหัว-ท้ายแล้วด้วย `_name.text.trim()` และ `_id.text.trim()` (บรรทัดที่ 51–52)
5. เรียก `setState(() => _count++)` (บรรทัดที่ 53) เพื่อเพิ่มตัวนับ `_count` และแจ้ง Flutter ให้เรียก `build()` ใหม่ในเฟรมถัดไป ทำให้ `Text('Registered: $_count')` (บรรทัดที่ 100) เปลี่ยนเลขบนหน้าจอ
6. เรียก `ScaffoldMessenger.of(context).showSnackBar(...)` (บรรทัดที่ 54–56) เพื่อแสดงแถบ SnackBar ข้อความ `'Registered: $name ($id)'` ด้านล่างหน้าจอ
7. วนลูปเรียก `c.clear()` บน controller ทั้ง 4 ตัว (`_name`, `_id`, `_email`, `_year` บรรทัดที่ 57–59) เพื่อล้างข้อมูลในทุกช่องกรอก

**ทำไม `_count++` ต้องอยู่ใน `setState` แต่การแสดง SnackBar ไม่ต้อง:**
- `_count` เป็นตัวแปร State ของ `_RegisterPageState` ที่ถูกใช้วาด UI ใน `build()` (`Text('Registered: $_count')`) ถ้าเพิ่ม `_count++` นอก `setState()` ค่าในตัวแปรจะเปลี่ยนจริง แต่ Flutter จะไม่รู้ว่า widget นี้ต้องวาดใหม่ ทำให้ตัวเลขบนหน้าจอยังแสดงค่าเดิม
- ส่วน `ScaffoldMessenger.of(context).showSnackBar(...)` เป็นการส่งคำสั่งไปยัง `ScaffoldMessengerState` ซึ่งเป็นตัวจัดการ SnackBar ที่มี state และ animation ของตัวเองอยู่แล้ว มันจะจัดการอัปเดตและวาด SnackBar ขึ้นมาบนหน้าจอเองโดยไม่จำเป็นต้องสั่ง `setState()` ของ `_RegisterPageState`

## Q3 · ลำดับการตรวจและค่าขอบ
**ทำไม `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว ตามลำดับนี้:**
เพราะแต่ละขั้นใช้หลัก early return โดยถือว่าเงื่อนไขก่อนหน้าผ่านแล้ว เพื่อให้ข้อความ error ตรงจุดและไม่ทำให้ผู้ใช้สับสน:
1. **ตรวจว่าง (`isEmpty`) ก่อน:** ถ้าผู้ใช้ไม่ได้กรอกอะไรเลยหรือกรอกแค่ช่องว่าง ควรแจ้ง `"Required"` ตรงๆ ไม่ใช่ไปแจ้ง `"Digits only"` หรือ `"Must be 7–10 digits"`
2. **ตรวจตัวเลข (`_digits.hasMatch`) ก่อนความยาว:** หากผู้ใช้พิมพ์ตัวอักษรปนมา เช่น `"66ab"` (4 ตัวอักษร) ถ้าไปตรวจความยาวก่อนผู้ใช้จะได้ข้อความ `"Must be 7–10 digits"` ซึ่งอาจทำให้พิมพ์ตัวอักษรเพิ่มแทนที่จะแก้ให้เป็นตัวเลขล้วน
3. **ตรวจความยาว (`< 7 || > 10`) เป็นขั้นสุดท้าย:** เมื่อแน่ใจแล้วว่าไม่ว่างและเป็นตัวเลขล้วน ข้อความ `"Must be 7–10 digits"` จึงถูกต้องและชัดเจนที่สุด

**ค่าขอบ (Boundary values) ที่เลือกทดสอบ:**
- **Year (ช่วงที่รับคือ 1–8):**
  1. `0` (ต่ำกว่าขอบล่าง 1 หน่วย): เลือกเพื่อตรวจว่า `year < 1` ปฏิเสธค่าที่อยู่นอกขอบล่างทันทีด้วย `"Must be 1–8"` และไม่ได้เขียนเงื่อนไขพลาดเป็น `<= 0` ที่อาจรับค่า `0` หรือผิดขอบ
  2. `9` (เกินขอบบน 1 หน่วย): เลือกเพื่อตรวจว่า `year > 8` ปฏิเสธค่าที่เกินขอบบนด้วย `"Must be 1–8"` (และได้ทดสอบ `1` กับ `8` ควบคู่ด้วยเพื่อยืนยันว่าค่าที่ขอบทั้งสองด้านผ่านทั้งหมด)
- **Student ID (ช่วงความยาวที่รับคือ 7–10 หลัก):**
  1. `"661234"` (6 หลัก — สั้นกว่าขอบล่าง 1 หลัก): เลือกเพื่อตรวจว่าความยาวต่ำกว่า 7 หลักถูกปฏิเสธด้วย `"Must be 7–10 digits"`
  2. `"66123456789"` (11 หลัก — ยาวเกินขอบบน 1 หลัก): เลือกเพื่อตรวจว่าความยาวเกิน 10 หลักถูกปฏิเสธด้วย `"Must be 7–10 digits"` (และได้ทดสอบความยาว 7 หลัก `"6612345"` กับ 10 หลัก `"6612345678"` ใน unit test เพื่อยืนยันว่าค่าขอบพอดีผ่านทั้งสองฝั่ง)

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | แสดง “Required” สีแดงครบทั้ง 4 ช่อง ไม่มี SnackBar ตัวนับยังเป็น “Registered: 0” |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | แสดง SnackBar “Registered: Nok (6612345)” (ตัดช่องว่างหัว-ท้ายออก) ช่องถูกล้างและตัวนับเพิ่มเป็น “Registered: 1” |
| AC3 | Student ID “66a2345” | “Digits only” | ใต้ช่อง Student ID แสดง “Digits only” สีแดง ไม่มี SnackBar ตัวนับไม่เปลี่ยน |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | ใต้ช่อง Student ID แสดง “Must be 7–10 digits” สีแดง ไม่มี SnackBar ตัวนับไม่เปลี่ยน |
| AC4 | Email “nok@mail” | “Invalid email” | ใต้ช่อง Email แสดง “Invalid email” สีแดง ไม่มี SnackBar ตัวนับไม่เปลี่ยน |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | กรอก 0 แสดง “Must be 1–8” และกรอก 9 แสดง “Must be 1–8” ทั้งสองครั้ง ไม่มี SnackBar ตัวนับไม่เปลี่ยน |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | กรอก 1 ผ่าน (แสดง SnackBar ล้างช่อง ตัวนับเพิ่ม) และกรอก 8 ผ่านเช่นกัน ไม่มีข้อความ error |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | แสดง SnackBar “Registered: Somchai Example (67117648)” ทุกช่องถูกล้างว่าง และตัวนับเปลี่ยนเป็น “Registered: 1” |

## การใช้ AI
ใช้ AI (Antigravity / Gemini) ช่วยวางแผนขั้นตอนการทำงานตามสไลด์ Lab T3, ช่วยเขียนและตรวจสอบโค้ด `lib/validators.dart` และ `lib/main.dart`, ช่วยรัน `flutter test` และทดสอบฟอร์มบนเว็บ รวมถึงช่วยเรียบเรียงคำอธิบายใน `answers.md` โดยผู้ทำได้ตรวจสอบการทำงานของโค้ดและผลทดสอบทั้งหมดแล้ว
