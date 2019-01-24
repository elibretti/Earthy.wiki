
# Database Schema
## Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
*has an attached photo through Amazon Web Services

## *Shops

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| name        | string    | not null, indexed              |
| description | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

*has 2 attached photos through Amazon Web Services
the user id holds the shop owners id


## Products

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| *shop_id    | integer   | not null, indexed, foreign key |
| **user_id   | integer   | not null, indexed, foreign key |
| title       | string    | not null, indexed              |
| description | string    | not null                       |
| price       | integer   | not null                       |
| *quantity   | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

*has an attached photo through Amazon Web Services
**products will be uploaded by a user until shop implementation
## Reviews

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| body        | string    | not null                       |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Shopping Cart Items

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


*  *to be implemented
