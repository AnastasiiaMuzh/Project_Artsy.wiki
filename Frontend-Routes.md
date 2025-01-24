## AUTHENTICATION
| Method | Route      | Description                                                |
|--------|------------|------------------------------------------------------------|
| `GET`  | `/login`   | This page displays a login form.                           |
| `POST` | `/login`   | This page displays a user authorization (login and redirect). |
| `GET`  | `/signup`  | This page displays a signup form.                          |
| `POST` | `/signup`  | This is a new user creation page.                          |
| `POST` | `/logout`  | This page logs out the user.                               |

---

## PRODUCTS/HOME
| Method   | Route                    | Description                                                        |
|----------|--------------------------|--------------------------------------------------------------------|
| `GET`    | `/`                      | Displays the home page (list all products).                        |
| `GET`    | `/products/:id`          | Displays a specific product (details).                             |
| `GET`    | `/products/new`          | Displays a new product creation form (for authorized sellers).     |
| `POST`   | `/products`              | Creates a new product (redirects to `/products/:id`).              |
| `GET`    | `/products/:id/edit`     | Displays a product update form (owner only).                       |
| `PUT`    | `/products/:id`          | Saves changes to the product (updates, for owner only).            |
| `DELETE` | `/products/:id`          | Deletes the product (owner only, redirects to `/products`).        |

---

## REVIEWS
| Method   | Route                                    | Description                                                        |
|----------|------------------------------------------|--------------------------------------------------------------------|
| `GET`    | `/products/:productId/reviews`          | Displays all reviews for the product.                              |
| `GET`    | `/reviews/:reviewId/edit`               | Displays a review updating form (owner only).                      |
| `POST`   | `/products/:productId/reviews`          | Creates a new review (form submission, only for authorized users). |
| `PUT`    | `/reviews/:reviewId`                    | Updates the review (owner only).                                   |
| `DELETE` | `/reviews/:reviewId`                    | Deletes the review (owner only).                                   |

---

## FAVORITES
| Method   | Route               | Description                                                        |
|----------|---------------------|--------------------------------------------------------------------|
| `GET`    | `/favorites`        | Displays "My Favorite Products" for the current user (authorized only). |
| `POST`   | `/favorites`        | Adds a product to favorites (button on the product page).          |
| `DELETE` | `/favorites/:id`    | Removes the product from favorites (button on the product page).   |

---

## STORES
| Method   | Route                     | Description                                                        |
|----------|---------------------------|--------------------------------------------------------------------|
| `GET`    | `/stores`                 | Displays a list of all stores.                                     |
| `GET`    | `/stores/new`             | Displays a form to create a new store (authorized users only).     |
| `POST`   | `/stores`                 | Processes the creation form (authorized users only).               |
| `GET`    | `/stores/:storeId`        | Displays a specific store (information, products, etc.).           |
| `GET`    | `/stores/:storeId/edit`   | Displays a form to update a store (owner only).                    |
| `PUT`    | `/stores/:storeId`        | Saves changes to the store (owner only).                           |
| `DELETE` | `/stores/:storeId`        | Deletes the store (owner only).                                    |

---

## Shopping Cart
| Method   | Route                     | Description                                                        |
|----------|---------------------------|--------------------------------------------------------------------|
| `GET`    | `/cart`                   | Displays the shopping cart page.                                   |
| `POST`   | `/cart/new/:productId`    | Adds a product to the cart.                                        |
| `DELETE` | `/cart/:productId`        | Removes a product from the cart.                                   |
| `POST`   | `/cart/checkout`          | Processes the checkout form and completes the transaction          |








