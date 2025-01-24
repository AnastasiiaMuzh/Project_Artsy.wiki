```

const mockReduxStore = {

 session: {

   user: {

     id: 1,

     firstName: "Jane",

     lastName: "Doe",

     email: "jane@gmail.com",

     username: "JaneLovesKnitting",

     cart: [1, 2], // array of product ids in cart?

     favorites: [1, 2],

   }

 },

  products: {

   allProducts: {

     1: {

       id: 1,

       name: "Handmade Ceramic Mug",

       price: 35,

       description: "A beautifully crafted ceramic mug.",

       category: "Drinkware",

       avgRating: 4.7,

       sellerId: 2,

       previewImage: 1 // references image Id

     },

     2: {

       id: 2,

       name: "Handknit Wool Scarf",

       price: 35,

       description: "Warm and cozy wool scarf.",

       category: "Scarves",

       avgRating: 4.9,

       sellerId: 3,

       previewImage: 2 // references image Id

     }

   },

   productDetails: {

     1: {

       id: 1,

       name: "Floral coffee Mug",

       description: "Each hand painted floral mug is made by hand so this is one of a kind.",

       price: 40,

       avgRating: 4.7,

       category: "Drinkware",

       Seller: {

         id: 2,

         firstName: "Alice",

         lastName: "Green",

         sellerRating: 4.8,

       },

       ProductImages: [

         { id: 1, url: "mug1.jpg", preview: true },

         { id: 2, url: "mug2.jpg", preview: false }

       ]

     }

   }

 },

 orders: {

   allOrders: {

     1: {

       id: 1,

       userId: 1,

       products: [

         { productId: 1, quantity: 2, price },

         { productId: 2, quantity: 1, price }

       ],

       totalPrice: 85,

       status: "Shipped",

     }

   },

   orderDetails: {

     1: {

       id: 1,

       userId: 1,

       products: [

         { productId: 1, quantity: 2 },

         { productId: 2, quantity: 1 }

       ],

       totalPrice: 85,

       status: "Shipped",

     }

   }

 },

 reviews: {

   reviewsByProduct: {

     1: [

       { id: 1, userId: 3, stars: 5, review: "Amazing quality! Love the design." },

       { id: 2, userId: 4, stars: 4, review: "Good mug, but I wish it was bigger." }

     ],

     2: [

       { id: 3, userId: 5, stars: 5, review: "This scarf is so cozy and warm!" }

     ]

   }

 },

 cart: {

   items: [

     { productId: 1, quantity: 2, price: 30 },

     { productId: 2, quantity: 1, price: 40 }

   ],

   totalPrice: 85

 }

};

 \
 \
 \