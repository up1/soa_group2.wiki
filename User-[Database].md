# User
User เป็น Collection ที่เก็บเกี่ยวกับข้อมูลของผู้ใช้งาน

## Constaint
* username : ชื่อผู้ใช้งานระบบ
* name : ชื่อ
* sex : เพศ
* birthDate : วันเกิด
* address : ที่อยู่
* email : อีเมล
* tel : เบอรโทรศัพท์
* cartId : รหัสตระกร้าสินค้า

## Schema
``` json
{
    "username" : "ชื่อผู้ใช้งานระบบ",
    "name" : "ชื่อ",
    "sex" : "เพศ",
    "birthDate" : "วันเกิด",
    "address" : "ที่อยู่",
    "email" : "อีเมล",
    "tel" : "เบอรโทรศัพท์",
    "cartId" : "รหัสตระกร้าสินค้า"
}
```

## Java Model
``` java
public class User {
    private String username;
    private String name;
    private String sex;
    private String birthDate;
    private String address;
    private String email;
    private String tel;
    private String cartId;
}
```

## Example
``` json
{
    "username" : "rudiger",
    "name" : "rudiger Lee",
    "sex" : "M",
    "birthDate" : "19/08/1993",
    "address" : "52/3 Ladkarabang, Ladkrabang, bangkok 10520",
    "email" : "rudiger@hotmail.com",
    "tel" : "089-523-7814",
    "cartId" : "58fe186a5908010005c52008"    
}
```