# Sign In
## Requset Format
### `Post /member/signin`
### Header
  * `content-type: "application/json"`
### Body
``` json
{
    "username" : "new",
    "password" : "1234"
}
```
## Respone Format
### Header
  * `content-type: "application/json"`
  * `status: 200`
### Body
``` json
{
    "access_token" : "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJuZXciLCJpYXQiOjE0OTMwNDc5MjMsImV4cCI6MTQ5MzA0ODUyM30.Kr4MFF1LM87jt0YKbwzQw0ZhiwMqryzM5oF-f7nbW7CknyB8vmRCGn4R0-veamR0_SKDKXvY5RT6tSDbc--2rw",
    "cartId" : "58fe186a5908010005c52008"
}
```
---------

# Sign Up
## Requset Format
### `Post /member/signup`
### Header
  * `content-type: "application/json"`
### Body
``` json
{
	"signIn": {
		"username": "new",
		"password": "1234"
	},
	"member": {
		"name": "kanathip sae-pae",
		"gender": "M",
		"birthDate": "21-08-2539",
		"address": "40/63 หมู่ 5 แขวงกระทุ่มราย เขตหนองจอก กทม 10530",
		"email": "new_za@msn.com",
		"tel": "0951140289"
	}
}
```
## Respone Format
### Header
  * `status: 201`
### Body
``` json
mark //username
```

# Member Profile
## Requset Format
### `Get /member/profile`
### Header
  * `accept: "application/json"`
## Respone Format
### Header
  * `status: 200`
  * `content-type: "application/json"`
### Body
``` json
{
  "username": "new",
  "name": "kanathip sae-pae",
  "gender": "M",
  "birthDate": "21-08-2539",
  "address": "40/63 หมู่ 5 แขวงกระทุ่มราย เขตหนองจอก กทม 10530",
  "email": "new_za@msn.com",
  "tel": "0951140289",
  "cartId": "58fe186a5908010005c52008"
}
```