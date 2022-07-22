### Pseudocode of Redux State Shape
```js
store = {
    session: {},
    ListAllRooms: {
      Rooms: {
        roomId: {
          city, state, country, name, price, numReviews, avgStarRating,
          images: [{},{}],
       }
     }
   },
    SingleRoom: {
      city, state, country, latitude, longitude, name, description, price, numReviews, avgStarRating,
      images: [],
      reviews: [{},{}],
      reservations: [{},{}],
      user as owner: {
        ownerId: {
          firstName, lastName
      }
    }
  },
    UserListings: {
      rooms: {
        address, city, state, country, latitude, longitude, name, description, price, numReviews, avgStarRating,
        previewImage: {
          imageId: {
            url
          }
       },
        reservations: [{},{}],
    }
  },
    UserReservations: {
      reservations: {
        startDate, endDate,
        room: {
          roomId: {
          address, city, state, country, latitude, longitude, name, description, price, numReviews, avgStarRating,
          previewImage: {
            imageId: {
              url
             }
           },
         }
       }
     }    
   }
 }
 ```
         
      
 
   