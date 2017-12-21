# Sample State

```
{
  session: {
     currentUser: {
       id: 1,
       username: "ayoung0131", 
       upcomingHostings: hostingsId
     },
   },
  errors: [],
  entities: {
    destinations: {
      1: {
        id: 1,
        name: Istanbul,
        country: Turkey,
        lat: 41.0082, 
        long 28.9784,
        host_ids: [1, 2, 3],
        image_url: "example.com/abc",
      },
    },
   users: {
    1: {
      id: 1,
      name: "Nilufer",
      imageUrl: "nilufer.jpeg",
      bio: "Hi, I'm Nilufer. I love meeting new people and showing them around Istanbul.",
      bioId: 1,
      isHost: true,
      hostRating: 4  
     },
    },
   hostings: {
    1: {
      hostId: 1,
      guestId(userID): 4, 
      startDate: "03-15-2018",
      endDate: "03-17-2018"
      }
    }
   reviews: {
      1: {
        guestId: 4,
        guestName: "Eddie",
        guestImageUrl: "eddie.png",
        hostId: 1,
        body: "Nilufer showed me all around the city... "
         rating: 5,
         photos: [
            {
             id: 5
             url: "example.com/xyz"
            }
          ]
        }
      }
    }
}
```


requestForm: {
        beginDate: "03-15-2018",
        endDate: "03-17-2018",
        numTravelers: 2,
        hostId: 1,
        guestId: 7,
        errors: []
