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
git clone https://github.com/up1/soa_group2.git
```
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_152244.jpg?alt=media&token=a6d1579d-cd28-423e-8595-60f9ced272a8)

4. Change Drive ไปที่ ZALADA ลง maven
```
apt install maven
```
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_152916.jpg?alt=media&token=5b5431c3-2e82-49ce-b07a-a785611ccea6)

5. ถ้ายังไม่มี jdk ให้ลง jdk ด้วย
```
apt install default-jdk
```
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/G3-1.PNG?alt=media&token=8260b5f0-423d-423e-a94c-85bd3b775b01)

6. Checkout git ไปที่ Develop
```
git checkout Develop
```
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_152122.jpg?alt=media&token=903dd682-78d9-4d76-ae1b-820fe2029c9e)

7. cd ไปยัง service ต่างๆเพื่อรันแต่ละ service
```
cd [tab]
```
เป็นการดูว่าเราจะเปิด service อะไรบ้าง
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_152049.jpg?alt=media&token=5227e00c-192e-4ce7-9624-11e179b2ffea)

7. build แต่ละ service
```
mvn clean package docker:build
```
ด้านล่างเป็นตัวอย่างการ build เพียง service หนึ่งเท่านั้น
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_153133.jpg?alt=media&token=3a25afbc-54bd-461b-b1da-60765c7f5dfe)

8. run service แต่ละอัน
```
docker run -d --name mongodb-zalada-member -e AUTH=no tutum/mongodb
docker run -d --name mongodb-zalada-stock -e AUTH=no tutum/mongodb
docker run -d --name mongodb-zalada-billing -e AUTH=no tutum/mongodb

docker run -d --name service-member --link mongodb-zalada-member -p 9004:9004 -e "JAVA_OPTS=-Xmx56m" zalada/service-member
docker run -d --name service-stock --link mongodb-zalada-stock -p 9001:9001 -e "JAVA_OPTS=-Xmx56m" zalada/service-stockmanage
docker run -d --name service-sale --link mongodb-zalada-stock -p 9003:9003 -e "JAVA_OPTS=-Xmx56m" zalada/service-sale
docker run -d --name service-billing --link mongodb-zalada-billing -p 9002:9002 -e "JAVA_OPTS=-Xmx56m" zalada/service-billing
```

9.เช็ค docker
```
docker ps
```
![](https://firebasestorage.googleapis.com/v0/b/testproject-da832.appspot.com/o/2017-05-01_160610.jpg?alt=media&token=be29b1be-cbbf-465c-8446-a428ce1c7ad0)