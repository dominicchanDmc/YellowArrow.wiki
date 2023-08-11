```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Micky"
      }
    },
    products: {
      1: {
        id: 1,
        product_name: "Amazon Smart Plug | Works with Alexa | control lights with voice | easy to set up and use",
        description:"Amazon Smart Plug works with Alexa to add voice control to any outlet.",
        price: 24.99,
        categories:"Smart Home",
        discount: 20,
        imgUrl: null  
      },
      2: {
        id: 2,
        product_name: "Amazon Smart Soap Dispenser, automatic 12-oz dispenser with 20-second timer, Works with Alexa",
        description:"",
        price: 34.99,
        categories:"Smart Home",
        discount: 10,
        imgUrl: null 
      }
    },
    ratings: {
        1: {
           id: 1, 
           product_id: 1,
           viewer_id: 1,
           overall_rating:4.0,
           review_headline: "Great smart plug to go with echo!",
           review:"It was easier than I expected"
          }
        2: {
          id: 2, 
          product_id: 1,
          viewer_id: 2,
          overall_rating:3.0,
          review_headline: "A Great Smart Plug Option with a Minor Size Concern - Still Highly Recommended",
          review:"If you're looking for a dependable smart plug that won't disappoin"
        }
    },
    orderHistory: {
      1:{
        id: 1, 
        user_id: 1,
        order_num:"1-123456-08082023",
        product_id:1,
        order_date:"08/07/2023",
        quantity:1,
        sale_price:24.99
      },
      2:{
        id: 2, 
        user_id: 1,
        order_num:"1-123456-08082023",
        product_id:2,
        order_date:"08/07/2023",
        quantity:1,
        sale_price:34.99
      },
    },
    cartItems : {
      1:{
        id: 1, 
        cart_id: 1,
        user_id:1,
        product_id:1,
        quantity:1
      },
      2:{
        id: 2, 
        cart_id: 1,
        user_id:1,
        product_id:2,
        quantity:2,
      }
    }
  },
  session: { currentUserId: 1 },
  errors: {
    usersErrors: ["Incorrect username/password"],
      ratingsErrors: ["Overall Rating cannot be blank","review cannot be blank"],
  }
}
```