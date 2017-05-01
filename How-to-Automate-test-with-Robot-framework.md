
## วิธีใช้ Robot Frame Work with Selenium Library
### โดยจะแบ่งเป็นส่วนๆ ดังนี้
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
>เป็นการ setting เพื่อบอกว่าเป็นการ import **Selenium Library**

_**หมายเหตุ คำว่า Library กับ Selenium2Library ต้องเว้นวรรคห่างกัน 4 space ขึ้นไปเท่านั้น_
***
### ส่วนที่สอง Variables

ส่วนนี้เอาไปสำหรับตั้งตัวแปรและใส่ค่าตัวแปรต่างๆที่จะเอาไปใช้บ่อย หรือ เพื่อให้สวยงาม

```robot
*** Variables ***
${TESTADDRESS}    https://www.youtube.com/watch?v=dQw4w9WgXcQ
${BROWSER}        chrome
${FIVESECOND}     5.0
${TENSECOND}      10.0
```
_**หมายเหตุ การตั้งตัวแปร ต้องเว้นวรรคระหว่างตัวแปรกับค่าที่จะใส่ 4 space ขึ้นไป_
***
