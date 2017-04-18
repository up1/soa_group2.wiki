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

6. Maven Clean Package
```
mvn clean package
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G3-2.PNG?alt=media&token=6cb45b26-fc59-4662-acbe-12cdff264de4)

7. สร้าง Container Database
```
docker container run -d --name mysql-user -e MYSQL_ROOT_PASSWORD=123456 -e MYSQL_DATABASE=user mysql:latest
```

8. ดูสถานะของ Docker
```
docker ps -a
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G5.PNG?alt=media&token=6fceb6b5-c432-40d2-bd6d-377e2a3bfdee)

9. สร้าง Docker Image
```
docker image build -t user-service .
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G6.PNG?alt=media&token=65025cc9-a785-409b-bc92-a332ee491e82)

10. ดูว่าตอนนี้ Docker มี Images อะไรบ้าง
```
docker images
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G6-1.PNG?alt=media&token=98bc63e7-0771-4d14-9524-e2637a77263c)

11. Link Docker ให้ Container connect ไปที่ MYSQL
```
docker container run -d --name user-service --link mysql-user -p 9001:9001 user-service
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G7.PNG?alt=media&token=7c87a7a1-4c2a-4131-9944-9fe336cc95df)

12. ดูผลลัพธ์
```
http://139.59.118.22:9001/user/1
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G8.PNG?alt=media&token=a849b738-39da-40d2-82e5-0c9038ba4b6e)


กรณีเกิด Error 
1. Stop Docker
```
docker container stop user-service
```

2. ดูสถานะ Docker (จะไม่มีข้อมูลอะไรเลย)
```
docker ps
```
3. Start Docker Database
```
docker container start mysql-user
```
4. Start Docker Service
```
docker container start user-service
```
5. ดูผลลัพธ์
```
http://139.59.118.22:9001/user/1
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G8.PNG?alt=media&token=a849b738-39da-40d2-82e5-0c9038ba4b6e)