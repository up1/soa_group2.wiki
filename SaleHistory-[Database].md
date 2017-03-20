# SaleHistory 
SaleHistory เป็น Collection เก็บ ประวัติการสั่งซื้อของผู้ใช้

## Constaint
* id : รหัสสินค้าสร้างขึ้นจากการสุ่มขึ่นมาและต้องไม่ซ้ำกัน
* Date : ต้องเป็น Unix Timestamp

## Schema
``` json
{
    "id" : "รหัสประวัติการสั่งซ์้อ",
    "product_id" : "รหัสสินค้า",
    "owner" : "คนที่เป็นเจ้าของสินค้า",
    "ponumber" : "หมายเลขใบสั่งซื้อ",
    "Date" : "วันเวลาที่ซื้อ",
    "amount" : "จำนวนที่ซื้อ",
    "Buyer" : "ชื่อผู้ซื้อ"
    
}
```

## Java Model
``` java
public class SaleHistory {

    private String id;
    private String product_id;
    private String owner;
    private String ponumber;
    private String Buyer;
    private Long Date;
    private int amount;


    

```

## Example
``` json
{
    "id" : "58c946f3198e251b73ecd1ac",
    "product_id" : "58c95380198e9228f7e4c19e",
    "owner" : "Jirateep",
    "ponumber" : "1",
    "Date" : "123123123",
    "amount" : "จำนวนที่ซื้อ",
    "Buyer" : "Kanathip"
    
}
```