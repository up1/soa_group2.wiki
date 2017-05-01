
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
```
>เป็นการ setting เพื่อบอกว่าใช้ **Selenium Library**

_**หมายเหตุ คำว่า Library กับ Selenium2Library ต้องห่างกัน 4 space ขึ้นไปเท่านั้น_
***