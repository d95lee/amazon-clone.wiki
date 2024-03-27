```js
{
entities: {
  users: {
    1: {
      id: 1,
      name: 'Andy Kim',
      email: 'andyorange@gmail.com' 
      },
    2: {
      id: 2,
      name: 'Daniel Smith',
      email: 'dsmithee@gmail.com' 
      },
    3: {
      id: 3,
      name: 'Sarah Lee',
      email: 'slee90@gmail.com' 
      },
  },
  products: {
    1: {
      id: 1,
      name: 'Lenovo X1 Thinkpad',
      price: '$799.99'
      description: 'Ultralight starting weight of just 1.12kg / 2.48lb'
      cart_id: 3,  
      },
    2: {
      id: 2,
      name: 'Macbook Air m3',
      price: '$1099.99'
      description: 'Sleek, lightweight laptop for professional or casual use'
      cart_id: 3,  
      },
    3: {
      id: 3,
      name: '27inch acer monitor',
      price: '$199.99'
      description: '144hz, 1080p made for gaming'
      cart_id: 4,  
      },
    },
  cart: {
    1: {
      id: 1,
      quantity: 5,
      product_id: 4,
      user_id: 3,
      },
    2: {
      id: 2,
      quantity: 10,
      product_id: 5,
      user_id: 6,
      }
    },
  review: {
    1: {
      id: 1,
      product_id: 'item 1',
      user_id: 1,
    },
    2: {
      id: 2,
      product_id: 6,
      user_id: 5,
    },
  }
 }
}
```