## Get list items that selling.
### `GET /sale`
#### Header
  * `Accept: "application/json"`
#### Response
  * `Status: 200`
#### Body
``` json
[
  {
    "id": "58cac2579e14bee8beb14cea",
    "name": "Nokia Avenger 4000",
    "detail": "Captain Swear Police edition",
    "price": 10900,
    "amount": 420,
    "owner": "Stan Lee",
    "saleDate": 1489683031,
    "editDate": null,
    "category": {
      "id": "58cac2019e14bee8beb14ce9",
      "name": "Electronic Accessory",
      "parents": [
        "Mobile and Tablet"
      ],
      "children": null
    }
  },
  {
    "id": "58cac2eb9e14c9dffb575c49",
    "name": "Samsung S7 plus",
    "detail": "Mobile Ultimate Function",
    "price": 25000,
    "amount": 170,
    "owner": "Kee Lim",
    "saleDate": 1489683179,
    "editDate": null,
    "category": {
      "id": "58cac2019e14bee8beb14ce9",
      "name": "Electronic Accessory",
      "parents": [
        "Mobile and Tablet"
      ],
      "children": null
    }
  },
  {
    "id": "58cac35b9e14c9dffb575c4a",
    "name": "OPPA GALAXY",
    "detail": "Smartphone gangnam style",
    "price": 14000,
    "amount": 721,
    "owner": "Pha Yoot",
    "saleDate": 1489683291,
    "editDate": null,
    "category": {
      "id": "58cac2019e14bee8beb14ce9",
      "name": "Electronic Accessory",
      "parents": [
        "Mobile and Tablet"
      ],
      "children": null
    }
  }
]
```
---------
## Get selling item information
---------
### `GET /sale/{id}`
#### Header
  * `Accept: "application/json"`
#### Response
  * `Status: 200`
#### Body
``` json
{
  "id": "58cac2579e14bee8beb14cea",
  "name": "Nokia Avenger 4000",
  "detail": "Captain Swear Police edition",
  "price": 10900,
  "amount": 420,
  "owner": "Stan Lee",
  "saleDate": 1489683031,
  "editDate": null,
  "category": {
    "id": "58cac2019e14bee8beb14ce9",
    "name": "Electronic Accessory",
    "parents": [
      "Mobile and Tablet"
    ],
    "children": null
  }
}
```