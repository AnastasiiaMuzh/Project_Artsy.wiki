# Artsy API Documentation




## **USER AUTHENTICATION/AUTHORIZATION**


### **All endpoints that require authentication**

All endpoints that require a current user to be logged in.



* Request: endpoints that require authentication
* Error Response: Require authentication
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "errors": {
        "message": "Authentication required"
    }
}
```



### **All endpoints that require proper authorization**

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).



* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "errors": {
        "message": "Unauthorized"
    }
}
```



### **Get the Current User**

Returns the information about the current user that is logged in.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/users/:userId
    * Body: none
* Successful Response when there is a logged in user
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith", 
    "username": "Smith_John",
    "email": "john.smith@gmail.com",
  }
}
```



* Successful Response when there is no logged-in user
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": null
}
```



### **Log In a User**

Logs in a current user with valid credentials and returns the current user's information.



* Require Authentication: false
* Request
    * Method: POST
    * Route path: /api/auth/login
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "email": "john.smith@gmail.com",
  "password": "secret password"
}
```



* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith", 
    "username": "Smith_John",
    "email": "john.smith@gmail.com",
  }
}
```



* Error Response: Invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "email": [
    "Email provided not found."
  ],
  "password": [
    "No such user exists.",
    "Password was incorrect."
  ]
}
```



* Error response: Body validation errors
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "email": [
        "This field is required."
    ],
    "password": [
        "This field is required."
    ]
}
```



### **Sign Up a User**

Creates a new user, logs them in as the current user, and returns the current user's information.



* Require Authentication: false
* Request
    * Method: POST
    * Route path: /api/auth/signup
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@gmail.com",
  "username": "JohnSmith",
  "password": "secret password"
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "username": "JohnSmith"
  }
}
```



* Error response: User already exists with the specified email or username
    * Status Code: 401
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "email": [
        "Email address is already in use."
    ],
    "username": [
        "Username is already in use."
    ]
}
```



* Error response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
    "email": [
        "This field is required."
    ],
    "username": [
        "This field is required."
    ],
    "firstName": [
        "This field is required."
    ],
    "lastName": [
        "This field is required."
    ],
    "password": [
        "This field is required."
    ]
}
```



## **Products**


### **Get all Products**

Returns all the products.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/products
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Products": [
    {
      "id": 1,
      "name": "Pure Cashmere Neck Warmer",
      "sellerId": 1,
      "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
      "price": 60,
      "category": "Scarf",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "avgRating": 4.5,
      "previewImage": "image url"
    }
  ]
}
```



### **Add Query Filters to Get All Products**


```
{
  "Products": [
    {
      "id": 1,
      "name": "Pure Cashmere Neck Warmer",
      "storeId": 1,
      "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
      "price": 60,
	"category": "Scarf"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "avgRating": 4.5,
      "previewImage": "image url"
    }
  ],
  "page": 2,
  "size": 20
}
```



* Error Response: Query parameter validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
  "errors": {
    "page": "Page must be greater than or equal to 1",
    "size": "Size must be between 1 and 20",
    "minPrice": "Minimum price must be greater than or equal to 0",
    "maxPrice": "Maximum price must be greater than or equal to 0"
  }
}
```



### **Get all Products being sold/owned by the Current User**

Returns all the products owned (created) by the current user.



* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/products/current
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Products": [
    {
      "id": 1,
      "name": "Pure Cashmere Neck Warmer",
	"sellerId": 1,
      "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
      "price": 60,
	"category": "Scarves"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "avgRating": 4.5,
      "previewImage": "image url"
    }
  ]
```



### **Get details of a Product from an id**

Returns the details of a product specified by its id.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/products/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "sellerId": 1,
  "name": "Pure Cashmere Neck Warmer",
  "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
  "price": 60,
  "category": "Scarves",
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36" ,
  "numReviews": 5,
  "avgStarRating": 4.5,
  "ProductImages": [
    {
      "id": 1,
      "url": "image url",
      "preview": true
    },
    {
      "id": 2,
      "url": "image url",
      "preview": false
    }
  ],
  }
```



* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}
```



### **Create a Product**

Creates and returns a new product.



* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/products
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "name": "Pure Cashmere Neck Warmer",
  "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
  "price": 60,
"category": "Scarves"
}
```



    
* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
"sellerId": 1,
  "name": "Pure Cashmere Neck Warmer",
  "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
  "price": 60,
"category": "Scarves",
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36"
}
```



    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
  "errors": {
    "name": "Name must be less than 50 characters",
    "description": "Description is required",
    "price": "Price must be a positive number"
	"category": "Category is required"
  }
}
```



### **Add an Image to a Product based on the Product's id**

Create and return a new image for a Product specified by id.



* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
    * Method: POST
    * Route path: /api/products/:id/productImages
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "url": "image url",
  "preview": true
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "url": "image url",
  "preview": true
}
```



* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}
```



* Error response: Cannot add any more images because there is a maximum of 10 images per resource
    * Status Code: 403
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Maximum number of images for this resource was reached"
}
```



### **Edit a Product**

Updates and returns an existing product.



* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
    * Method: PUT
    * Route path: /api/products/:Id
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "name": "Pure Cashmere Neck Warmer",
  "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
  "price": 60,
"category": "Scarves"
}
```



     
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 

```
{
      "id": 1,
      "name": "Pure Cashmere Neck Warmer", 
"sellerId": 1,
      "description": "100% Cashmere neck warmer in beautiful neutral and earthy colors.",
      "price": 60,
	"category": "Scarf"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
```



    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
  "errors": {
   "name": "Name must be less than 50 characters",
    "description": "Description is required",
    "price": "Price must be a positive number"
	"category": "Category is required"
  }
}
```



    
* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}

```



    


### **Delete a Product**

Deletes an existing product.



* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/products/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}
```



    
* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}
```



## **REVIEWS**


### **Get all Reviews of the Current User**

Returns all the reviews written by the current user.



* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/reviews/current
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Reviews": [
    {
      "id": 1,
      "productId": 1,
      "buyerId": 1,
      "review": "Awesome product! Will buy again!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
      },
      "Products": {
        "id": 1,
        "name": "Wireless Bluetooth Earbuds with Noise Cancellation",
        "storeId": 1,
        "sellerId": 1,
        "price": 123,
        "description": "Immerse yourself in exceptional audio quality with our Wireless Bluetooth Earbuds. Designed for seamless connectivity and superior sound, these earbuds feature advanced noise cancellation technology, ensuring uninterrupted listening even in noisy environments.",
        "category": "Technology",        
        "previewImage": "image url"
      },
      "ReviewImages": [
        {
          "id": 1,
          "url": "image url"
        }
      ]
    }
  ]
}
```



### **Get all Reviews by a Product's id**

Returns all the reviews that belong to a product specified by id.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/reviews/:productId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Reviews": [
    {
      "id": 1,
      "productId": 1,
      "buyerId": 1,
      "review": "Awesome product! Will buy again!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
      },
      "ReviewImages": [
        {
          "id": 1,
        "reviewId": 1
          "url": "image url"
        }
      ],
    }
  ]
}
```



* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}
```



### **Create a Review for a Product based on the Product's id**

Create and return a new review for a product specified by id.



* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/reviews/products/:productId
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "review": "Awesome product! Will buy again!!",
  "stars": 5,
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "productId": 1,
  "buyerId": 1,
  "review": "Awesome product! Will buy again!",
  "stars": 5
}
```



* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
  "errors": {
    "review": "Review text is required",
    "stars": "Stars must be an integer from 1 to 5",
  }
}
```



* Error response: Couldn't find a Product with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product couldn't be found"
}
```



* Error response: Review from the current user already exists for the Product
    * Status Code: 500
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "User already has a review for this product"
}
```



### **Add an Image to a Review based on the Review's id**

Create and return a new image for a review specified by id.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: POST
    * Route path: /api/reviews/:id
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "url": "image url"
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "url": "image url"
}
```



* Error response: Couldn't find a Review with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review couldn't be found"
}
```



* Error response: Cannot add any more images because there is a maximum of 10 images per resource
    * Status Code: 403
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Maximum number of images for this resource was reached"
}
```



### **Edit a Review**

Update and return an existing review.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: PATCH
    * Route path: /api/reviews/:id
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "review": "Awesome product! Will buy again!",
  "stars": 5,
}
```



* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "productId": 1,
  "buyerId": 1,
  "review": "Awesome product! Will buy again!",
  "stars": 5,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-20 10:06:40"
}
```



    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
  "errors": {
    "review": "Review text is required",
    "stars": "Stars must be an integer from 1 to 5",
  }
}
```



* Error response: Couldn't find a Review with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review couldn't be found"
}
```



### **Delete a Review**

Delete an existing review.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/reviews/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}

```



* Error response: Couldn't find a Review with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review couldn't be found"
}
```



## **IMAGES**


### **Delete a Product Image**

Delete an existing image for a Product.



* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/products/:productsId/:imageId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}

```



     
* Error response: Couldn't find a Product Image with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product Image couldn't be found"
}
```



    


### **Delete a Review Image**

Delete an existing image for a Review.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/reviews/:url
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}
```



    
* Error response: Couldn't find a Review Image with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review Image couldn't be found"
}
```


## **FAVORITES**


### **Get all favorites**

Returns all favorites for the current user


* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/favorites
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Favorites": [
     {
            "id": 16,
            "productId": 11,
            "userId": 1
            "Product": {
                "id": 11,
                "name": "Natural Lip Balm - Shea Butter Formula",
                "previewImage": "https://images.pexels.com/photos/6187571/pexels-photo-6187571.jpeg?auto=compress&cs=tinysrgb&w=600",
                "price": "6.00"
            },
        },
]
}
```




### **Add a Favorite**

Creates and returns a new favorite.



* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/favorites
    * Headers:
        * Content-Type: application/json

    
* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
   "productId": 2
}
```



    
* Error Response: Missing input
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "errors": {
    "productId": "Product ID is required"
  }
}
```


* Error Response: Product is not found
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product not found"
}
```

* Error Response: product already exists
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message":" Product already in favorites"
}
```

    


### **Delete a favorites**

Delete an existing favorites for the current user.



* Require Authentication: true
* Require proper authorization: favorites must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/favorites/:favoriteId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully removed from favorites"
}
```



    
* Error response: Couldn't find a favorite with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Product not in favorites"
}
```



# CART ROUTES

All endpoints in this section require authentication. If the user is not logged in, they will receive a `401 Unauthorized` error.

---

## Get User's Shopping Cart

Returns the current user's shopping cart with product details and the total price.

**Require Authentication:** `true`

### Request

- **Method:** `GET`
- **Route path:** `/api/cart`
- **Body:** `none`

### Successful Response

- **Status Code:** `200`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "success": true,
  "cart": [
    {
      "id": 1,
      "productId": 1,
      "quantity": 2,
      "product": {
        "name": "Product Name",
        "price": 19.99,
        "imageUrl": "https://example.com/image.jpg"
      }
    }
  ],
  "totalPrice": 39.98,
  "itemCount": 1
}
```

### Error Response: Internal Server Error

- **Status Code:** `500`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "error": "Failed to fetch cart. Please try again later."
}
```

---

## Add Item to Cart

Adds a product to the current user's shopping cart.

**Require Authentication:** `true`

### Request

- **Method:** `POST`
- **Route path:** `/api/cart/item`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "productId": 1,
  "quantity": 2
}
```

### Successful Response

- **Status Code:** `201`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "message": "Item added to cart",
  "itemId": 1,
  "quantity": 2,
  "productId": 1
}
```

### Error Responses

#### Missing required field:
- **Status Code:** `400`

#### Body:
```json
{
  "error": "Missing required field: productId"
}
```

#### Invalid product ID or quantity:
- **Status Code:** `400`

#### Body:
```json
{
  "error": "Invalid product ID format"
}
```

#### Product not found:
- **Status Code:** `404`

#### Body:
```json
{
  "error": "Product not found"
}
```

#### Self-purchase attempt:
- **Status Code:** `403`

#### Body:
```json
{
  "error": "Cannot add your own product to cart"
}
```

#### Internal server error:
- **Status Code:** `500`

#### Body:
```json
{
  "error": "Internal server error. Please try again later."
}
```

---

## Decrease Item Quantity in Cart

Decreases the quantity of an item in the cart. If the quantity reaches zero, the item is removed.

**Require Authentication:** `true`

### Request

- **Method:** `PATCH`
- **Route path:** `/api/cart/item/:item_id`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "quantity": 1
}
```

### Successful Response

- **Status Code:** `200`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "message": "Cart item quantity updated",
  "itemId": 1,
  "newQuantity": 1
}
```

### Error Responses

#### Invalid quantity:
- **Status Code:** `400`

#### Body:
```json
{
  "error": "Quantity must be at least 1"
}
```

#### Cart item not found:
- **Status Code:** `404`

#### Body:
```json
{
  "error": "Cart item not found"
}
```

#### Unauthorized access:
- **Status Code:** `403`

#### Body:
```json
{
  "error": "Not authorized to modify this cart"
}
```

#### Internal server error:
- **Status Code:** `500`

#### Body:
```json
{
  "error": "Internal server error. Please try again later."
}
```

---

## Remove Item from Cart

Removes an item from the cart.

**Require Authentication:** `true`

### Request

- **Method:** `DELETE`
- **Route path:** `/api/cart/items/:item_id`
- **Body:** `none`

### Successful Response

- **Status Code:** `200`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "success": true,
  "message": "Item removed",
  "itemId": 1
}
```

### Error Responses

#### Cart item not found:
- **Status Code:** `404`

#### Body:
```json
{
  "error": "Cart item not found"
}
```

#### Unauthorized access:
- **Status Code:** `403`

#### Body:
```json
{
  "error": "Not authorized to modify this cart"
}
```

#### Internal server error:
- **Status Code:** `500`

#### Body:
```json
{
  "error": "Internal server error. Please try again later."
}
```

---

## Checkout

Processes the cart checkout and creates an order.

**Require Authentication:** `true`

### Request

- **Method:** `POST`
- **Route path:** `/api/cart/checkout`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "shippingAddress": "123 Main St, City, Country"
}
```

### Successful Response

- **Status Code:** `201`
- **Headers:**
  - `Content-Type: application/json`

#### Body:
```json
{
  "message": "Order created",
  "orderId": 1,
  "total": 39.98,
  "buyerName": "John Doe",
  "shippingAddress": "123 Main St, City, Country",
  "email": "john.doe@example.com"
}
```

### Error Responses

#### Missing shipping address:
- **Status Code:** `400`

#### Body:
```json
{
  "error": "Shipping address is required"
}
```

#### Empty cart:
- **Status Code:** `400`

#### Body:
```json
{
  "error": "Cart is empty"
}
```

#### Internal server error:
- **Status Code:** `500`

#### Body:
```json
{
  "error": "Checkout failed. Please try again later."
}
```

