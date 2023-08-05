```js
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "blue_macaw"
        }
      },
      products: {
        1: {
          id: 1,
          product_name: "Amazon Smart Plug | Works with Alexa | control lights with voice | easy to set up and use",
          price: 24.99,
          categories:"Smart Home,"
          on_sale:true,
          discount: 20,
          imgUrl: null  
        },
        2: {
          id: 2,
          product_name: "Amazon Smart Soap Dispenser, automatic 12-oz dispenser with 20-second timer, Works with Alexa",
          price: 34.99,
          categories:"Smart Home,"
          on_sale:true,
          discount: 20,
          imgUrl: null 
        }
      },
      productDetails: {
          1:{
            id: 1, 
            product_id: 1,
            detail_name1:"Size",
            detail_value1: "3.2” x 1.5” x 2.2” (80 mm x 38 mm x 57 mm)",
            detail_name2:"Weight",
            detail_value2: "3.1 oz. (87 grams) Actual size and weight may vary by manufacturing process",
            sub_rating_name_1:"Easy to install",
            sub_rating_name_2:"Voice Recognition",
            imgUrl: null 
          },
          2:{
            id: 2, 
            product_id: 2,
            detail_name1:"Use",
            detail_value1: "Indoor use only.",
            detail_name2:"Max soap holding capacity",
            detail_value2: "12 fl. oz.",
            sub_rating_name_1:"Easy to use",
            sub_rating_name_2:"Motion detection",
            imgUrl: null 
          },
      },
      ratings: {
          1: {
             id: 1, 
             product_id: 1,
             userId: 1,
             overall_rating:3.5,
             sub_rating_1: 3.0,
             sub_rating_2: 2.0,
             review_headline: "Great smart plug to go with echo!",
             review:"It was easier than I expected"
          }
          2: {
            id: 2, 
            product_id: 1,
            userId: 2,
            overall_rating:3.0,
            sub_rating_1: 3.0,
            sub_rating_2: null,
            review_headline: "A Great Smart Plug Option with a Minor Size Concern - Still Highly Recommended",
            review:"If you're looking for a dependable smart plug that won't disappoin"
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