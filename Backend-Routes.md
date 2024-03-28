## API Endpoints

### `users`
+ `GET /api/users` - Returns user profile with personal information
+ `POST /api/users` - Create account

### `session`
+ `GET /api/session` - Returns session info
+ `POST /api/session` - Creates new session in order to login
+ `DELETE /api/session` - Deletes session in order to logout

### `cart_items`
+ `GET /api/cart` - Returns cart info
+ `POST /api/cart` - Adds items to cart 
+ `PATCH /api/cart` - Edits items in cart 
+ `DELETE /api/cart` - Deletes items from cart

### `products`
+ `GET /api/products` - Shows all products
+ `GET /api/products/:id` - Shows a specific product 