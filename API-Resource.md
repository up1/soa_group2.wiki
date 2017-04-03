# API Resource
## **Sale**

| **Resource** | **HTTP Method** | **Description** |
| --- | --- | --- |
| /sales | GET | list items that selling |
| /sales/{id} | GET | get selling item information |
| /sale/category/{categoryName} | GET | Get a list of products  base on category |
| /cart | POST | create new cart |
| /cart/{id} | POST | add product to cart |
| /cart/{id} | GET | get cart information |
| /cart/{id} | PUT | update item in cart |
| /buyhistory | POST | Create a buy history |
| /buyhistory/{memberId} | GET | Get a list of selected member&#39;s buy history |
| /buyhistory/{memberId}/{poNumber} | GET | Get an information of selected purchase order |
| /salehistory | POST | Get a list of |
| /salehistory/member/{memberId} | GET | Get a sale history of selected member   |
| /salehistory/product/{productId} | GET | Get a product's sale history   |

## **Stock**

| **Resource** | **HTTP Method** | **Description** |
| --- | --- | --- |
| /product | GET | Get a list products in stock |
| /product | POST | Create additional product in stock |
| /product/{id} | GET | Get stocked product information |
| /product/{id} | PUT | Update information of stocked product |
| /product/{id} | DELETE | Remove a selected product from stock |
| /product/category/{categoryName} | GET | Get a list of products  base on category |
| /product/image | POST | Add image in stock |
| /product/image/{productId} | GET | Get image of product |
| /category | POST | Create additional product&#39;s category |
| /category | GET | Get a list of product&#39;s categories |
| /category/{name} | GET | Get a category&#39;s information |
| /category/{name} | PUT | Modify a selected category&#39;s information |
| /category/{name} | DELETE | Remove a selected category |


## **Billing**

| **Resource** | **HTTP Method** | **Description** |
| --- | --- | --- |
| /purchaseorder | GET | Get a list of purchase orders. |
| /purchaseorder/{id} | GET | Get a selected purchase order&#39;s information |
| /purchaseorder/{id} | PUT | Update a selected purchase order |
| /purchaseorder/{id}/cancel | PATCH | Cancel a selected purchase order |
| /purchaseorder | POST | Create new a purchase order from a given cart |
| /payslip/unpaid | GET | Get list of non-pays pay slip |
| /payslip/paid | GET | Get list of paid pays slip |
| /payslip/outoftime | GET | Get a list of pay slip that out of time |
| /payslip/paid/{poNumber} | PATCH | Paid the pay slip |
| /bill | GET | Get a list of bills |
| /bill/{id} | GET | Get a bill&#39;s information |

## **Notification**

| **Resource** | **HTTP Method** | **Description** |
| --- | --- | --- |
| /notification | GET | get list of notifications |
| /notification/{id} | GET | get notification information |
| /notification/ | POST | create new notification |
| /notification/bill | POST | Sent a bill notification email |
| /notification/purchaseorder | POST | Sent a purchase order email |
| /notification/payslip | POST | Sent a pay slip email |
| /notification/outofstock | POST | Sent a product out of stock notification to its owner |

## **Member**

| **Resource** | **HTTP Method** | **Description** |
| --- | --- | --- |
| /member | GET | get list of members |
| /member/{id} | GET | get member information |
| /member/forgotpassword | POST | create new password to E-mail |
| /member/forgotpassword | POST | use forgot password function |
| /member/signup | POST | create new member |
| /member/signin | POST | login |
| /member/profile | GET | get member profile |
| /member/profile | PUT | update member profile |
| /member/logout | POST | logout |