1. เปิด cmd ขึ้นมา 
```
ssh root@xxx.xx.xxx.xx
```
เมื่อกด Enter จะขึ้นให้กรอกรหัสผ่าน
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G1.PNG?alt=media&token=af8f35c3-92b6-4f38-b24c-bb4d320dcadb)

2. ตรวจสอบเวอร์ชั่นของ Docker 
```
docker version
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G2.PNG?alt=media&token=13f046ce-a919-4148-b48c-796b2782e2f2)

3. Clone จาก Git ลง Docker
```
git clone https://github.com/up1/demo-service.git
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G3.PNG?alt=media&token=ce7a4517-21c3-4882-859d-99646c6cd08c)

4. Change Drive ไปที่ user-service ลง maven
```
apt install maven
```

5. ถ้ายังไม่มี jdk ให้ลง jdk ด้วย
```
apt install default-jdk
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G3-1.PNG?alt=media&token=8260b5f0-423d-423e-a94c-85bd3b775b01)
