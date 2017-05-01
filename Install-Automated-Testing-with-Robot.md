1. ดาวน์โหลดและติดตั้ง Python 2.7 จาก [Website](https://www.python.org/downloads/)
สามารถทดสอบได้ด้วยการเปิด cmd และใช้คำสั่ง
```
python
```
หากมีข้อความขึ้นว่า python is not recognised as an internal or external command
ให้ตรวจสอบว่าใน Path ของ Environment Variable มี Path เหล่านี้หรือไม่ ถ้าไม่มีให้เพิ่มลงไป
```
\Python27
\Python27\Scripts
\Python27\chromedriver
```
หากติดตั้ง Python เวอร์ชั่นตั้งแต่ 2.7.9 ขึ้นไปให้ข้ามไปข้อ 4

2. ดาวน์โหลดไฟล์ [get-pip.py](https://bootstrap.pypa.io/get-pip.py)

3. เปิด cmd ในโฟลเดอร์ที่เก็บไฟล์ get-pip.py และใช้คำสั่ง
```
python get-pip.py
```

4. หากติดตั้ง Python เวอร์ชั่นตั้งแต่ 2.7.9 ขึ้นไปให้เปิด cmd และใช้คำสั่ง
```
python -m pip install -U pip
```

5. สามารถดาวน์โหลด robot framework ผ่าน cmd ได้ด้วยคำสั่ง
```
pip install robotframework
```

6. ดาวน์โหลด selenium library ผ่าน cmd ได้ด้วยคำสั่ง
```
pip install robotframework-selenium2library
```

7. หลังจากสร้างไฟล์ Robot แล้ว สามารถ run ได้ด้วยคำสั่ง
```
Robot <ชื่อไฟล์>.robot
```