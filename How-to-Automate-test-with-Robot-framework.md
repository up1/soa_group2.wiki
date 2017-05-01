
## วิธีใช้ Robot Frame Work ด้วย Selenium Library
### โดยหลักๆ จะแบ่งเป็นส่วนๆ ดังนี้
 1. Settings
 2. Variables
 3. Keywords
 4. Test Cases
***
### ส่วนแรก Settings
สร้างไฟล์ .robot ขึ้นมาแล้วเปิด code editor แล้วใส่ setting ตามนี้

```robot
*** Settings ***
Library           Selenium2Library
Test Setup        Start browser
Test Teardown     Close All Browsers
```
> เป็นการ setting เพื่อบอกว่าเป็นการ import **Selenium Library**

_**หมายเหตุ คำว่า Library กับ Selenium2Library ต้องเว้นวรรคห่างกัน 4 space ขึ้นไปเท่านั้น_
***
### ส่วนที่สอง Variables

ส่วนนี้เอาไปสำหรับตั้งตัวแปรและใส่ค่าตัวแปรต่างๆที่จะเอาไปใช้บ่อย หรือ เพื่อให้สวยงาม

```robot
*** Variables ***
${TESTADDRESS}    https://www.youtube.com/
${BROWSER}        chrome
${FIVESECOND}     5.0
${TENSECOND}      10.0
```
_**หมายเหตุ การตั้งตัวแปร ต้องเว้นวรรคระหว่างตัวแปรกับค่าที่จะใส่ 4 space ขึ้นไป_
***
### ส่วนที่สาม Keywords

Keywords คือการกระทำที่เราตั้งค่าให้ว่า จะให้ทำอะไรบ้างเช่น

```robot
*** Keywords ***
Start browser
    Open Browser    ${TESTADDRESS}    ${BROWSER}
    Maximize Browser Window
```
> จาก code ข้างบน จะทำการสร้าง keyword ชื่อ **Start browser** ขึ้นมา ซึ่งเมื่อเราเอา keyword ไปใช้จริงจะเกิดการกระทำ 2 อย่าง ดังนี้
>> 1. เปิดเว็บบราวเซอร์ จาก ตัวแปร **${BROWSER}** ซึ่งก็คือ google chrome นั่นเอง
>> 2. ขยายหน้าต่่างเว็บบราวเซอร์ให้เต็มจอ

_**หมายเหตุ การตั้ง keyword นั้นต้องพิมพ์ชื่อ keyword และเคาะ enter หนึ่งครั้งเพื่อเว้นบรรทัด เสร็จแล้วก็ต้องเว้นวรรค 4 space (ด้วยการเคาะ spacebar) แล้วจึงใส่ คำสั่งว่า จะให้ทำอะไร และก็ต้องดูว่า คำสั่งนั้นต้องการ argument ด้วยหรือไม่ ถ้ามีเช่น คำสั่ง Open Browser เมื่อพิมพ์ Open Browser เสร็จก็ต้อง เว้นวรรค 4 space แล้วจึงใส่ค่า argument ต่างๆ ดังตัวอย่างข้างต้น_
***
