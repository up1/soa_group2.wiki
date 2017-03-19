# Item
Item เป็น Collection ที่เก็บเกี่ยวกับรายละเอียดของสินค้า

## Constaint
* id : รหัสสินค้า
* owner : เจ้าของสินค้า
* name : ชื่อสินค้า
* detail : รายละเอียยดสินค้า
* price : ราคาสินค้า
* amount : จำนวนสินค้า
* saleDate : วันที่เริ่มขาย
* editDate : วันที่มีการแก้ไข
* category : หมวดสินค้า

## Schema
``` json
{
    "id" : "รหัสสินค้า",
    "owner" : "เจ้าของสินค้า",
    "name" : "ชื่อสินค้า",
    "detail" : "รายละเอียดสินค้า",
    "price" : "ราคาสินค้า",
    "amount" : "จำนวนสินค้า",
    "saleDate" : "วันที่เริ่มขาย",
    "editDate" : "วันที่มีการแก้ไข",
    "category" : "หมวดสินค้า"
}
```

## Java Model
``` java
public class Item{
    private String id;
    private String owner;
    private String name;
    private String detail;
    private double price;
    private int amount;
    private String saleDate;
    private String editDate;
    private String category;
}
```

## Example
``` json
  {
    "id" : "1492835",
    "owner" : "Kim Lee",
    "name" : "Nokia Avenger 4000",
    "detail" : "Caption Swear Police edition",
    "price" : "27500",
    "amount" : "420",
    "saleDate" : "19/3/2017",
    "editDate" : "null",
    "category" : "Mobile and Tablet"
  }
```