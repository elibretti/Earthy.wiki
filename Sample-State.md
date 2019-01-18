# Sample State

```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "sally445",
        image_url:"https://cdn.pixabay.com/photo/2015/10/01/16/43/sally.jpg"
      },
      25: {
        id: 25,
        username: "mary555",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/mary.jpg"
      }
    }
    shops: {
      21: {
        id: 1,
        name: "Simply Made"
        descrption: "Simple and elegant jewlery"
        userId: 11,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo1.jpg"
        bannerUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo1.jpg"
      },
      22: {
        id: 2,
        name: "Handmade Happiness",
        descrption: "Handmade gifts to make you and those you love happy!"
        userId: 25,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo2.jpg"
        bannerUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo1.jpg"
      },
      23: {
        id: 3,
        name: "SuperKnit",
        descrption: "Luxury Knitted Goods",
        userId: 11,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo3.jpg"
        bannerUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/logo1.jpg"
      },
    products: {
      11: {
        id: 1,
        title: "Peace Bracelet"
        descrption: "Beautiful bracelet with ornate glass beads"
        image_url:  imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/bracelet.jpg"
        shopId: 21
        price: 12.50
        avgRating: 3.1
      },
      21: {
        id: 1,
        title: "Crocheted Rug"
        descrption:"Handmade rug from local experts"
        image_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/rug.jpg"
        shopId: 23
        price: 55.70
        avgRating: 3.6
      },
      31: {
        id: 1,
        title: "Knitted Headband"
        descrption: "Grey knitted headband perfect for cold days"
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/headband.jpg":
        shopId: 22,
        price: 21.30
        avgRating: 4.5
      },
    reviews: {
      16: {
        id: 1,
        userId: 11,
        productId: 31,
        rating: 4,
        body: "Great so cute"
      },
      26: {
        id: 2,
        userId: 25,
        productId: 11,
        rating: 5,
        body: "OMG love"
      }
    },
    shoppingCart: {
     987: {
        id: 987,
        productId: 11,
        quantity: 1
     },
     567: {
        id: 567,
        productId: 12,
        quantity: 2
     }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    NewUser: ["Username and/password cannot be blank"],,
    ReviewForm: ["Rating cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```