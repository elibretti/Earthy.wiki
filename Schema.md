## Users

 Column Name     | Data Type | Details                   
-----------------|-----------|---------------------------
 id              | integer   | not null, primary key     
 username        | string    | not null, indexed         
 email           | string    | not null, indexed, unique 
 password_digest | string    | not null                  
 session_token   | string    | not null, indexed, unique 
 created_at      | datetime  | not null                  
 updated_at      | datetime  | not null                  


## Shops
+-------------+-----------+--------------------------------+
| Column Name | Data Type | Details                        |
+-------------+-----------+--------------------------------+
| id          | integer   | not null, primary key          |
+-------------+-----------+--------------------------------+
| user_id     | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| name        | string    | not null, indexed              |
+-------------+-----------+--------------------------------+
| created_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
| updated_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+

## Products
+-------------+-----------+--------------------------------+
| Column Name | Data Type | Details                        |
+-------------+-----------+--------------------------------+
| id          | integer   | not null, primary key          |
+-------------+-----------+--------------------------------+
| shop_id     | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| title       | string    | not null, indexed              |
+-------------+-----------+--------------------------------+
| description | string    | not null                       |
+-------------+-----------+--------------------------------+
| image_url   | string    | not null                       |
+-------------+-----------+--------------------------------+
| price       | integer   | not null                       |
+-------------+-----------+--------------------------------+
| created_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
| updated_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+

## Reviews
+-------------+-----------+--------------------------------+
| Column Name | Data Type | Details                        |
+-------------+-----------+--------------------------------+
| id          | integer   | not null, primary key          |
+-------------+-----------+--------------------------------+
| user_id     | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| product_id  | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| title       | string    | not null                       |
+-------------+-----------+--------------------------------+
| body        | string    | not null                       |
+-------------+-----------+--------------------------------+
| rating      | integer   | not null                       |
+-------------+-----------+--------------------------------+
| created_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
| updated_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+

## Shopping Cart
+-------------+-----------+--------------------------------+
| Column Name | Data Type | Details                        |
+-------------+-----------+--------------------------------+
| id          | integer   | not null, primary key          |
+-------------+-----------+--------------------------------+
| user_id     | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| created_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
| updated_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+

## Shopping Cart Items
+-------------+-----------+--------------------------------+
| Column Name | Data Type | Details                        |
+-------------+-----------+--------------------------------+
| id          | integer   | not null, primary key          |
+-------------+-----------+--------------------------------+
| cart_id     | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| product_id  | integer   | not null, indexed, foreign key |
+-------------+-----------+--------------------------------+
| quantity    | integer   | not null                       |
+-------------+-----------+--------------------------------+
| created_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
| updated_at  | datetime  | not null                       |
+-------------+-----------+--------------------------------+
