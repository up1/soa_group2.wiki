1. เปิด Command Line ขึ้นมา

2. ใช้คำสั่ง `set JAVA_HOME=C:\Program Files\Java\<เวอร์ชั่นของ Java>` เพื่อสร้าง Environment Variable ที่มีชื่อว่า JAVA_HOME

3. ใช้คำสั่ง `set PATH=.;%JAVA_HOME%\bin;%PATH%` เพื่อเพิ่ม Java ลงใน Environment Path

4. ใช้คำสั่ง `javac -version` เพื่อตรวจสอบความถูกต้อง