# Category

Category เป็น Collection ที่เก็บข้อมูลประเภทสินค้าต่างๆ ที่อยู่ภายในระบบ 


## Constraint
* id : ต้องเป็นค่าที่สุ่มขึ้นและต้องไม่ซ้ำกัน
* current : ชื่อของประเภทสินค้าปัจจุบัน
* parents : array ของชื่อป่่่่ระเภทสินค้าที่ category นี้สืบทอดมา
* childs : array ของชื่อป่่่่ระเภทสินค้าที่สืบทอด category นี้

## Schema
``` json
{
    "id" : "รหัสประเภทสินค้",
    "current" : "ชื่อประเภทสินค้า",
    "parent" : ["ประเภทสินค้าที่สืบทอดลงมา"],
    "childs" : ["ประเภทสินค้าที่สืบทอด Category นี้"]
}
```

## Java Model

``` java
public class Category{
    private String id;
    private String current;
    private ArrayList<String> parents;
    private ArrayList<String> childs;
}
```

## Example
``` json
{
    "id" : "12",
    "current" : "Smart Phone",
    "parent" : ["IT", "Communication"],
    "child" : ["Case", "Screen Protector"]
}
```