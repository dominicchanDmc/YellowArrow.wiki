# Backend Routes
## HTML
+ `GET /` - `StaticPagesController#FrontendIndex`
## API Endpoints
## `users`
`POST /api/users` - sign up
## `session`
`GET /api/session` - restore session

`POST /api/session` - log in

`DELETE /api/session` - log out

## `products`
`GET /api/products` - returns products (filtered by name/categories)

`GET /api/chirps/:id` - returns product detail and all the reviews for this products

## `reviews`
`GET /api/reviews` - returns reviews by user Id

`POST /api/review` - creates a review

`PATCH /api/review/:id` - edit a review

`DELETE /api/review/:id` - remove a review

## `orders`
`GET /api/orders` - returns order history by user Id

`POST /api/orders` - creates a orders (check out the shopping cart, login required)

## `cartItems`
`GET /api/cartItems ` - returns cartItem by user Id or guest_token

`POST /api/cartItems ` - creates cartItems

`PATCH /api/cartItems/:id` - edit  cartItems

`DELETE /api/cartItems/:id` - remove a cartItems
