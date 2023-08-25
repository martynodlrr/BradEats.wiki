```js
store = {
  session: {
    user: {
      userData
    }
  },
  Restaurants: {
    restaurants: {
      [restaurantsId]: {
        restaurantsData,
      }
    }
  },
  Reviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData
        }
    },
  },
  shoppingCart: {
               [
    items: {
      [itemId]: {
        itemData
      }
    },
   ]
  },
};