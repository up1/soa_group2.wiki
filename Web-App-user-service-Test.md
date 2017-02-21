Web App user service Test
===================
Step 1 :: Start service at port 9001
```
$cd user-service
$mvn clean install  && java -jar ./target/user-service.jar
```

Step 2 :: Start web application at port 9000
```
$cd user-service
$mvn spring-boot:run -Dserver.port=9000
```

Result

![Result-fail](https://raw.githubusercontent.com/up1/soa_group2/master/Image/origin-request-error.png)

----------
Fix Error
-------------
#### In Controller, add this line of code below.
```
@CrossOrigin(origins = "*") // this line only
public class UserController{}();
```

Result

![Result-pass](https://raw.githubusercontent.com/up1/soa_group2/master/Image/origin-request-pass.png)

> **Note:**  default Cross Origin Resource Sharing is not allowed to use cross **_port_** or domain.
