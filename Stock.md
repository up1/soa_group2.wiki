# Get a list of products in stcok
## Request Format
### `GET /prodcut`
### Header
   * `Accept: "application/json"`
## Response Format
### Header
   * `Content-type: "application/json"`
   * `Status: 200`
### Body
``` json
[
    {
        "id": "58c95380198e9228f7e4c19e",
        "name": "Nokia Avenger 4000",
        "detail": "Captain Swear Police edition",
        "price": 10900,
        "amount": 420,
        "owner": "Stan Lee",
        "saleDate": 1489589120,
        "editDate": 1489589120,
        "category": 
        {
            "id": "58c946f3198e251b73ecd1ac",
            "name": "Electronic Accessory",
            "childs": ["Backup Battery"],
            "parents": ["IT"]
        }
    }
]
```
# Create new Product
## Request Format
### `POST /product`
### Header
   * `Content-type: "application/json"`
### Body
``` json
{
    "name": "Samsung Ga",
    "detail": "Captain Swear Police edition",
    "price": 10900,
    "amount": 420,
    "owner": "Stan Lee",
    "saleDate": 1489589120,
    "editDate": 1489589120,
    "category": 
    {
        "id": "58c946f3198e251b73ecd1ac",
        "name": "Electronic Accessory",
        "childs": ["Backup Battery"],
        "parents": ["IT"]
    }
}
```

# Get information of select product
## Request Format
### `GET /product/{id}`
### Header
   * `Accept: "application/json"`
## Response Format
### Header
   * `Content-type: "application/json"`
   * `Status: 200`
### Body
``` json
{
    "id": "58c95380198e9228f7e4c19e",
    "name": "Nokia Avenger 4000",
    "detail": "Captain Swear Police edition",
    "price": 10900,
    "amount": 420,
    "owner": "Stan Lee",
    "saleDate": 1489589120,
    "editDate": 1489589120,
    "category": 
    {
        "id": "58c946f3198e251b73ecd1ac",
        "name": "Electronic Accessory",
        "childs": ["Backup Battery"],
        "parents": ["IT"]
    }
}
```

# Update information of select product
## Request Format
### `PUT /product/{id}`
### Header
   * `Accept: "application/json"`
## Response Format
### Header
   * `Content-type: "application/json"`
   * `Status: 200`
### Body
``` json
{
    "name": "Nokia Avenger 4000",
    "detail": "Captain Swear Police edition",
    "price": 15000,
    "amount": 420,
    "owner": "Stan Lee",
    "saleDate": 1489589120,
    "editDate": 1489589120,
    "category": 
    {
        "id": "58c946f3198e251b73ecd1ac",
        "name": "Electronic Accessory",
        "childs": ["Backup Battery"],
        "parents": ["IT"]
    }
}
```
# Delete select product out of stock
## Request Format
### `DELETE /product/{id}`
### Header
   * `Accept: "text/plain; charset=utf-8"`
## Response Format
### Header
   * `Content-type: "text/plain; charset=utf-8"`
   * `Status: 200`
### Body
```
// Prodcut's id
58c95380198e9228f7e4c19e
```

# Add image of selected product
## Request Format
### `POST /product/image?productId={id}`
### Header
   * `Content-type: "multipart/form-data"`
### Body
```
Product's Image
```
## Response Format
### Header
   * `Content-type: "text/plain; charset=utf-8"`
   * `Status: 201`
### Body
```
// Prodcut's id
58c95380198e9228f7e4c19e
```

# Get Image of selected product
## Request Format
### `GET /product/image/{productId}`
### Header
   * `Accept: "image/jpeg"`
### Body
## Response Format
### Header
   * `Content-type: "image/jpeg"`
   * `Content-Disposition: attachment; filename="{filename.jpg}"`
   * `Status: 200`
### Body
```
Image of Selected Product
```