![image](https://user-images.githubusercontent.com/95883222/172428786-95c766b8-8222-447a-9ebf-4b12422ec9b2.png)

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



