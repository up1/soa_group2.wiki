# Log In
Log In เป็น Collection ที่เก็บเกี่ยวกับการล็อกอินเข้าสู่ระบบ

## Constaint
* username : ชื่อผู้ใช้งานระบบ
* password : รหัสผ่านของผู้ใช้งานระบบ

## Schema
``` json
{
    "username" : "ชื่อผู้ใช้",
    "password" : "รหัสผ่าน",
    "role" : ["ประเภทผู้ใช้งาน"]
}
```

## Java Model
``` java
public class LogIn{
    private String username;
    private String password;
    private ArrayList<String> role;
}
```

## Example
``` json
{
    "username": "rudiger",
    "password": "043a718774c572bd8a25adbeb1bfcd5c0256ae11cecf9f9c3f9f4c3f526d0e52befa89",
    "role" : ["user"]
}
```