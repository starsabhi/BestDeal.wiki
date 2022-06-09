
![image](https://user-images.githubusercontent.com/95883222/172494886-b59df450-ef76-4160-86f4-1848186bd773.png)


#  Users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| username | string | unique, not null|
|email|string|not null, unique, indexed|
|password|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* user hasMany reviews
* user hasMany cart_items

#  Products
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name| string | not null|
| price| float | not null|
| imageUrl| string | not null|
| description| text | not null|
| productInfo| text | not null|
| category| string | not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* product belongsTo order
* product hasMany OrderList


#  Reviews
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|   userId  | integer   | not null, foreign key|
| content| text | not null|
| rating | integer | not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* review belongsTo user
* review belongsTo product

#  Order
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|   userId  | integer   | not null, foreign key|
|    totalPrice| integer   | not null|
| quantity | integer | not null|
| placed | boolean | not null |
|created_at|datetime|not null|
|updated_at|datetime|not null|
* order belongsTo user
* order belongsTo product

#  OrderList
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key, unique|
|   orderId  | integer   | not null, foreign key|
|   productId  | integer   | not null, foreign key|
* OrderList belongs to order
* order hasMany products
* 

