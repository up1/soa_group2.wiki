# API Resource

## Sale
|Resource|HTTP Method|Description|
|------------|-------------|------------|
|/sales|GET|list items that selling|
|/sales/:id|GET|get selling item information|
|/sales/cart/:id|GET|get cart information|
|/sales/cart|POST|create new cart|
|/sales/cart|PUT|update item in cart|
|/sales/done|GET|List of item that will check bill|
|/sales/done|POST|check bill|

## Stock
|Resource|HTTP Method|Description|
|------------|-------------|------------|
|/stock|GET|get list items in stock|
|/stock/:id|GET|get stock item information|
|/stock|POST|create new item in stock|
|/stock|PUT|update information of stock item|

## Bill
|Resource|HTTP Method|Description|
|------------|-------------|------------|
|/bill|GET|get list of bills|
|/bill|POST|create new bill|
|/bill/:id|GET|get bill information|
|/bill/unpaid|GET|get list of not pay bill|
|/bill/unpaid|POST|create new bill from current items in cart|
|/bill/paid|GET|get list of pay bill|
|/bill/paid|POST|paid the bill|

## Notification
|Resource|HTTP Method|Description|
|------------|-------------|------------|
|/notification|GET|get list of notification|
|/notification/:id|GET|get notification information|
|/notification/|POST|create new notification|

## Member
|Resource|HTTP Method|Description|
|------------|-------------|------------|
|/member|GET|get list of members|
|/member/:id|GET|get member information|
|/member/forgot_pass|POST|create new password to E-mail|
|/member/forgotpass|POST|use forgot password function|
|/member/signup|POST|create new member|
|/member/signin|POST|login|
|/member/buyhistory|GET|get member buying hisotory|
|/member/buyhistory|POST|create new buying history|
|/member/profile|GET|get member profile|
|/member/profile|PUT|update member profile|
|/member/logout|POST|logout|
