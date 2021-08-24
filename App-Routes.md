# Backend Routes

## 1. /users
* `POST /users` --> creates user
* `POST /users/login` --> logs the user in
* `POST /users/signup` --> signs up the user
* `GET  /users/id` --> for internal session info (profile)

## 2. /items
* `GET  /item` --> get batch of items for splash page
* `GET  /item/id` --> get a specific item
* `GET  /item/category` --> get a specific category of items
* `GET  /item/price` --> get a specific price/price range of items
* `GET  /item/brand` --> get a specific brand of items

## 3. /payment
* `GET /payment` --> get users payment info
* `POST /payment` --> update users payment info

# Frontend Routes

* `/` --> splash/home page
* `/login` --> log in form
* `/signup` --> sign up form
* `/profile` --> renders user's profile
* `/cart` --> renders all items a users has in their cart
* `/<id>` --> renders the items show page
* `/<category>` --> renders the items with specific categories attached
* `/search` --> renders the results from the search