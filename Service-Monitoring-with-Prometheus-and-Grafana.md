1. เพิ่ม Dependency ในไฟล์ pom.xml ของ service ที่ต้องการ monitor
```
<dependency>
    <groupId>com.moelholm</groupId>
    <artifactId>prometheus-spring-boot-starter</artifactId>
    <version>1.0.1</version>
</dependency>
```
2. Download และแตกไฟล์ Prometheus จาก [Website](https://prometheus.io/download/)
3. ในโฟลเดอร์ที่แตกไฟล์ไว้ เปิดไฟล์ prometheus.yml และเพิ่ม code ในส่วนของ scrape_configs
```
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'order-service'
    scrape_interval: 5s
    metrics_path: '/prometheus'
    static_configs:
      - targets: ['localhost:9001']
```
4. Run prometheus.exe
5. Run service ที่สร้างไว้
    - ตรวจสอบสถานะได้ที่ http://localhost:9090/targets

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/targetcheck.png?alt=media&token=4199f481-2351-49bc-9a8f-40d8a29b7ee5)

6. Download และแตกไฟล์ Grafana จาก [Website](http://docs.grafana.org/installation/windows/)
7. ในโฟลเดอร์ Grafana ที่แตกไฟล์ไว้ เปิดเข้าโฟลเดอร์ bin และ Run grafana-server.exe
8. Login Grafana ผ่านทาง http://localhost:3000/ ด้วย Username: admin และ Password: admin

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafanalogin.png?alt=media&token=d9aaf552-8d89-4a04-8fba-70c0d03c656f)

9. คลิกไอคอน Grafana มุมซ้ายบนและเลือก Data Sources

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafanalogo.png?alt=media&token=dabbc196-80db-4721-8987-e2a259b68da2)

10. กดเลือกปุ่ม Add data source
11. ใส่ข้อมูลหน้า Config และเลือก Save & Test เมื่อใส่ข้อมูลเสร็จแล้ว

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafanaeditdatas.png?alt=media&token=83b08cec-ecf3-48d7-aba7-9b69203c71e2)

12. คลิกไอคอน Grafana มุมซ้ายบน เลือก Dashboard แล้วเลือก New

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafananewboard.png?alt=media&token=91a233d8-9068-454c-b9f2-8d9f117729ca)

13. คลิกที่หัวข้อ Graph คลิกที่ Panel Title และคลิก Edit
14. ในหน้าต่างใหม่ที่ปรากฎขึ้นมา เลือกหน้าต่าง Metrics ในช่อง Panel data source ให้เลือก data source ที่เราพึ่งสร้างไป

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafanaingraph.png?alt=media&token=97b23fb9-e9d0-4718-9fc2-2a3ed9322fb1)

15. ใส่ Query ของ Prometheus ลงในช่อง Query แล้วรอแสดงผลกราฟ (ตัวอย่าง [Query](https://prometheus.io/docs/querying/examples/))

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/grafanaexegraph.png?alt=media&token=c031169b-dad3-46dc-bad9-7b7dc871ef31)