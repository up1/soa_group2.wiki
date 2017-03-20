# Category

Category เป็น Collection ที่เก็บข้อมูลประเภทสินค้าต่างๆ ที่อยู่ภายในระบบ 


## Constraint
* id : ต้องเป็นค่าที่สุ่มขึ้นและต้องไม่ซ้ำกัน
* name : ชื่อของประเภทสินค้าปัจจุบัน
* parents : array ของชื่อป่่่่ระเภทสินค้าที่ category นี้สืบทอดมา
* children : array ของชื่อป่่่่ระเภทสินค้าที่สืบทอด category นี้

## Schema
``` json
{
    "id" : "รหัสประเภทสินค้",
    "name" : "ชื่อประเภทสินค้า",
    "parent" : ["ประเภทสินค้าที่สืบทอดลงมา"],
    "children" : ["ประเภทสินค้าที่สืบทอด Category นี้"]
}
```

## Java Model

``` java
public class Category{
    private String id;
    private String name;
    private ArrayList<String> parents;
    private ArrayList<String> children;
}
```

## Example
``` json
  {
    "id": "58c946f3198e251b73ecd1ac",
    "name": "Electronic Accessory",
    "children": [
      "Backup Battery"
    ],
    "parents": [
      "IT"
    ]
  }
```