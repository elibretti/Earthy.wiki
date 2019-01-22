# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - for user show page
+ `POST /api/users` - sign up
+ *`PATCH /api/users/:id` - sign up

### *`shops`
+ `GET /api/shops` - for shop search feature
+ `POST /api/shops` - create a shop
+ `GET /api/shops/:id` - returns a shop
+ `PATCH /api/shops/:id` - edit a shop
+ `DELETE /api/shops/:id` - remove a shop


### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns relevant products and for product search (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns product
+ `POST /api/shops/:shop_id/products` - creates a product if logged in and shop owner
+ `PATCH /api/shops/:shop_id/products/:id` - edit a product if logged in and shop owner
+ `DELETE /api/shops/:shop_id/products/:id` - remove a product if logged in and shop owner

### `shopping_cart_items`
+ `GET /api/shopping_cart_items` - returns all shopping cart items
+ `POST /api/shopping_cart_items` - creates shopping cart item
+ `DELETE /api/shopping_cart_items/:id` - remove a shopping cart item
+ `PATCH /api/shopping_cart_items/:id` - edits a shopping cart item

### `reviews`
+ `GET /api/products/:id/reviews` - returns all reviews for a product
+ `POST /api/products/:id/reviews` - creates a review if logged in
+ `PATCH /api/products/:product_id/reviews/:id` - edit a review if logged in and review author
+ `DELETE /api/reviews/:id` - remove a review if logged in and review author

***to be implemented