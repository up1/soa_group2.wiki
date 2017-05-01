# การกำหนด Size Docker
ปัญหาการ Down ของ Container ที่สร้างมาจาก image ของ Spring boot ที่พบเจอเกิดจากปัญหา memory ไม่พอที่จะทำงานพร้อมกันหลายๆ Container ได้ 

![](https://firebasestorage.googleapis.com/v0/b/upload-file-95291.appspot.com/o/Screenshot_15.png?alt=media&token=2aff73db-b372-405d-abdb-ac4bdbfb71fe)

ซึ่งเราสามารถดูได้ว่า container นั้นมี process อะไรทำงานอยู่บ้าง โดยใช้คำสั่ง

`docker exec {container's name} top -m `

จะได้ผลลัพธ์ดังรูป

![](https://firebasestorage.googleapis.com/v0/b/upload-file-95291.appspot.com/o/Screenshot_17.png?alt=media&token=e7b9f154-6082-4686-9af6-029d080f4480)

ซึ่งเราสามารถกำหนด Heap Size ของ java ได้โดยการกำหนด JAVA_OPTS ตอนรัน container แต่ต้องแก้ไขไฟล์ `Dockerfile` โดยการเพิ่มคำสั่ง `exec` เพื่อให้สามารถรับค่า JAVA_OPTS ได้โดยไม่ถูกมองว่าเป็น Spring-boot variable

``` docker
FROM frolvlad/alpine-oraclejdk8:slim
VOLUME /tmp
ADD {service name}.jar app.jar
RUN sh -c 'touch /app.jar'
ENV JAVA_OPTS=""
ENTRYPOINT [ "sh", "-c", "exec java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ] 
```

จากนั้นทำการรัน container

`docker run -d -e "JAVA_OPTS=-Xmx{heap size}" {spring-boot image}`

ผลลัพธ์

![](https://firebasestorage.googleapis.com/v0/b/upload-file-95291.appspot.com/o/Screenshot_16.png?alt=media&token=00a0e2ac-60ea-404a-9e97-bbeac47da3d3)

