# Product
Product เป็น Collection ที่เก็บเกี่ยวกับสินค้าที่มีผู้ประกาศขายลงในระบบ

## Constaint
* id : รหัสสินค้าสร้างขึ้นจากการสุ่มขึ่นมาและต้องไม่ซ้ำกัน
* amount : จำนวนสินค้าต้องไม่เป็นจำนวนติดลบ
* saleDate & editDate : ต้องเป็น Unix Timestamp
* category : ต้องเก็บประเภทสินค้าและประเภทสินค้าที่เป็น Parent
* salteDate & editDate : เก็็บข้อมูลแบบ Long

## Schema
``` json
{
    "id" : "รหัสสินค้า",
    "name" : "ชื่อสินค้า",
    "detail" : "รายละเอียดของสินค้า",
    "price" : "ราคาต่อหน่วย",
    "amount" : "จำนวนสินค้าที่ขาย",
    "owner" : "Username ของผู้ขายส",
    "saleDate" : "วันแรกที่สินค้าถูกประกาศขาย",
    "editDate" : "วันล่าสุดที่รายละเอียดของสินค้าถูกแก้ไข",
    "category" : {"ประเภทสินค้า"}
}
```

## Java Model
``` java
public class Product{
    private String id;
    private String name;
    private String detail;
    private Integer price;
    private Integer amount;
    private String owner;
    private Long saleDate;
    private Long editDate;
    private Category category;
}
```

## Example
``` json
{
    "id" : "213",
    "name" : "Iphone 7 Plus 64 GB",
    "detail" : "Lastest Apple's Product. I just use it for 7 days",
    "price" : "30000",
    "amount" : "1",
    "owner" : "kanathips",
    "saleDate" : "123213231",
    "editDate" : "123123123",
    "category" : {"current" : "Smart Phone", "parent" : ["IT"]}
}
```