![image](https://user-images.githubusercontent.com/95883222/172433389-79cbb757-2c67-4468-8b5f-d16130979769.png)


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
| description| text | not null|
| productInfo| text | not null|
| category| string | not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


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

#  Cart
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|   userId  | integer   | not null, foreign key|
|   productId  | integer   | not null, foreign key|
| quantity | integer | not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* cart belongsTo user
* cart belongsTo product

