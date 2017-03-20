# Cart
Cart เป็น Collection ที่เก็บสินค้าที่ผู้ใช้เก็บไว้เพื่อใช้ในการชำระเงินซื้อ

## Constaint
* id : รหัสตะกร้าสินค้าสร้างขึ้นจากการสุ่มขึ่นมาและต้องไม่ซ้ำกัน
* cartType : จะเป็นได้แค่ 2 ค่าคือ 0 และ 1 สำหรับผู้ใช้ไม่ระบุตัวตนและผู้ใช้ระบุตัวตน
* ownerName : จะเป็นค่า "anonymous" หากเจ้าของตะกร้าสินค้าเป็นผู้ใช้ไม่ระบุตัวตน
* products: สินค้าทั้งหมดในตระกร้า
* createDate : Timestamp เก็บข้อมูลแบบ Long

## Schema
``` json
{
    "id" : "รหัสสินค้า",
    "cartType" : "ชื่อสินค้า",
    "ownerName" : "username ของผู้เป็นเจ้าของตะกร้าสินค้า",
    "products" : ["สินค้าทั้งหมดที่อยู่ในตะกร้ารวมทั้งจำนวนสั่งซื้อ"],
    "createDate" : "วันที่สร้างตะกร้าสินค้า",
}
```

## Java Model
``` java
public class Product{
    private String id;
    private Integer cartType;
    private String ownerName;
    private ArrayList<Product> products;
    private Long createDate;
}
```

## Example
``` json
{
  "id": "58cf96c3177c9ec466a52683",
  "cartType": 0,
  "ownerName": "anonymous",
  "products": [
    {
      "id": "58cd1fb00153fb8a198c3887",
      "name": "Nokia Special Avenger 6000",
      "detail": "Iron Man 3 promotional item.",
      "price": 0,
      "amount": 30,
      "owner": "Stan Lee",
      "saleDate": 1489838000,
      "editDate": 1489852589,
      "category": {
        "id": "58c946f3198e251b73ecd1ac",
        "name": "Electronic Accessory",
        "childs": [
          "Backup Battery"
        ],
        "parents": [
          "Mobile and Tablet"
        ]
      }
    }
  ],
  "createDate": 1489999555
}
```