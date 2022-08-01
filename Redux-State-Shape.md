### Pseudocode of Redux State Shape
```js
store = {
    session: {
      id, firstName, lastName, email
   },
    listAllRooms: {
      rooms: {
        roomId: {
          city, state, country, name, price, numReviews, avgStarRating,
          images: [{},{}],
       }
     }
   },
    findRoom: {
      city, state, country, latitude, longitude, name, description, price, numReviews, avgStarRating,
      images: [{}, {}],
      reviews: [{},{}],
      reservations: [{},{}],
      user as owner: {
        ownerId: {
          firstName, lastName
      }
    }
  },
    userListings: {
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
    userReservations: {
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
         
      
 
   