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

## Schema
``` json
{
    "username" : "ชื่อผู้ใช้งานระบบ",
    "name" : "ชื่อ",
    "sex" : "เพศ",
    "birthDate" : "วันเกิด",
    "address" : "ที่อยู่",
    "email" : "อีเมล",
    "tel" : "เบอรโทรศัพท์"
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
    
}
```

## Example
``` json
  {
    "username" : "rudiger",
    "name" : "rudiger Lee",
    "sex" : "male",
    "birthDate" : "19Aug1993",
    "address" : "10/3 Ladkarabang, Ladkrabang, bangkok 10520",
    "email" : "rudiger@hotmail.com",
    "tel" : "0895237814"
  }
```