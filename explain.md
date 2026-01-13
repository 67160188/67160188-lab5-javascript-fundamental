## JavaScript Fundamentals Explanation

เอกสารนี่้จัดทำขึ้นเพื่ออธิบายการทำงานของโค๊ดว่าแสดงผลลัพธ์มาได้อย่างไร

## 01-variables.js - 6. Challenge: Create a Person Obje
```
=== Challenge: Person Object ===
Student object:
{
  firstName: 'Alice',
  lastName: 'Smith',
  age: 20,
  gpa: 3.8,
  courses: [ 'HTML', 'CSS', 'JavaScript' ],

}

```
## อธิบายการทำงาน
โค้ดสร้าง object student เพื่อแทนข้อมูลของบุคคลหนึ่งคน
ภายใน object มีทั้งข้อมูล (ชื่อ อายุ GPA วิชาที่เรียน) และฟังก์ชันสำหรับเรียกใช้ข้อมูล
ใช้ this เพื่อเข้าถึงข้อมูลภายใน object เดียวกัน
เรียกใช้ method เพื่อแสดงชื่อเต็มและข้อมูลสรุปของนักเรียน
ใช้ join() รวมข้อมูลใน array รายวิชาให้แสดงเป็นข้อความบรรทัดเดียว

## 02-functions.js - 8. Returning Objects, 9. Function as Parameter (Callback)

```
  firstName: 'John',
  lastName: 'Doe',
  age: 30,
  email: 'john.doe@example.com',
```
## อธิบายการทำงาน
โค้ดสร้างฟังก์ชัน createUser เพื่อส่งกลับ object ผู้ใช้
ภายใน object มีข้อมูล เช่น ชื่อ นามสกุล อายุ และ email
รวมทั้งฟังก์ชัน getFullName() และ getAge() สำหรับเรียกใช้ข้อมูล
ใช้ this เพื่อเข้าถึงค่าภายใน object เดียวกัน
เมื่อเรียกฟังก์ชัน createUser() จะได้ object กลับมาและสามารถเรียก method หรือ property ภายในได้ทันที

## 03-control-flow 

```
User name: John
User profile: undefined
```
## อธิบายการทำงานของโค้ด
ใช้ optional chaining (?.) เพื่อป้องกัน error เมื่อค่าที่เรียกเป็น null
ตัวดำเนินการ || จะเลือกค่าที่เป็นจริงตัวแรก
เมื่อเจอค่าที่ใช้งานได้แล้ว JavaScript จะหยุดตรวจทันที

## Form Validation
```
Valid user: { isValid: true, errors: [] }
Invalid user: { isValid: false, errors: [...] }
```
## อธิบายการทำงานของโค้ด

ตรวจสอบข้อมูลแต่ละช่องด้วย if/else
หากข้อมูลไม่ถูกต้องจะเก็บข้อความแจ้งเตือนไว้ใน array
สุดท้ายดูจำนวน error เพื่อสรุปว่าฟอร์มผ่านหรือไม่

## 04-loops.js
## 9. Chaining Methods

```
Even numbers squared: 4, 16, 36, 64, 100

```

## อธิบายการทำงานของโค้ด

ใช้ filter() คัดเฉพาะค่าที่ต้องการ
ต่อด้วย map() เพื่อแปลงค่า
และ join() เพื่อรวมผลลัพธ์เป็นข้อความเดียว

## 10. Challenge: Student Grades

```
Names: Alice, Bob, Charlie, Diana, Eve
Class average: 87.00
Top scorer: Alice (95)
```
## อธิบายการทำงานของโค้ด

ใช้ map() เพื่อดึงชื่อออกมา
ใช้ reduce() ในการคำนวณค่าเฉลี่ย
ใช้ sort() เพื่อเรียงคะแนนจากมากไปน้อย
ทำให้ทราบนักเรียนที่ได้คะแนนสูงสุด

## 05-integration.js

## 5: Integration - Quiz Application

```
FINAL SCORE: 3/5 (60.0%)
GRADE: D
```
## อธิบายการทำงานของโค้ด

ก็บคำถามและตัวเลือกไว้ใน array
ใช้วนลูปเพื่อตรวจคำตอบทีละข้อ
เก็บผลลัพธ์เพื่อนำไปคำนวณคะแนน
สรุปผลและแสดงเกรดในตอนจบ