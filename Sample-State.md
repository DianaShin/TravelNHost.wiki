# Sample State

```
{
  session: {
     currentUser: {
       id: 1,
       username: "selma@gmail.com",
       first_name: "Selma"
       last_name: "Sosic' 
       location: "Mostar",
       country: "Bosnia",
       isHost: true, 
       hostRating: 5, 
       imageUrl: "selma.jpg",
       gender: "female", 
       age: 28, 
       about: "I am graduate student studying arcitecture at Mostar Univversity. I love Bosnian coffee, meeting new people, and practicing my English. ",
       reviews: [1, 2, 3]
       photos: [1, 2, 3, 4, 5, 6, 7, 8, 9],
       myTravelPlans(hostings_ids): [2, 3],
       myGuests(hostings_ids): [4, 5]   
     },
   },
  entities: {
    destinations: {
      1: {
        id: 1,
        name: "Istanbul",
        country: "Turkey",
        lat: 41.0082, 
        long 28.9784,
        host_ids: [1, 2, 3],
        hero_image_url: "example.com/abc",
      },
    },
   users: {
    1: {
       id: 2,
       first_name: "Mustafa"
       last_name: "Sehzade' 
       location: "Istanbul",
       country: "Turkey",
       isHost: true, 
       hostRating: 5, 
       imageUrl: "mustafa.jpg",
       gender: "male", 
       age: 38, 
       about: "Are you a fan of 'A Magnificent Century?' Let me tell you all about it. "
       photos: []   
       reviews: [4, 5]
     },
    2: {
       id: 3,
       first_name: "Beren"
       last_name: "Saat' 
       location: "Istanbul",
       country: "Turkey",
       isHost: true, 
       hostRating: 4, 
       imageUrl: "beren.jpg",
       gender: "male", 
       age: 38, 
       about: "I'm a country girl now living the life in Istanbul. I'll show you around this beautiful city. "
       photos: [], 
       reviews: [6, 7]   
     },
    },
   hostings: {
    1: {
      id: 1
      hostId: 1,
      guestId: 2, 
      destinationId: 1,
      startDate: "03-15-2018",
      endDate: "03-17-2018",
      status: "accepted" 
      }
    }
  reviews: {
   1: {
        id: 1
        hostId: 1
        guestId: 2,
        guestName: "Mustafa",
        guestImageUrl: "mustafa.jpg",
        body: "Amazing host! I had the best time in Mostar!"
        rating: 5, 
       }
   2: {
        id: 1
        hostId: 1
        guestId: 3,
        guestName: "Beren",
        guestImageUrl: "beren.jpg",
        body: "Highly recommended! Selma welcomed me to her home and made me the best cup of Bosnian coffee"
        rating: 5, 
      }
    }
   ui: {
       loading: true/false,
    },
   errors: {
    signup: ["Password is too short (minimum 6 characters)." "Username already exists."], 
    login: ["Incorrect username/password combination"],
    profileCompletionForm: ["Required fields cannot be blank."]
    requestHostingForm: ["Request end date cannot be before request start date."],
    reviewForm: ["Body cannot be blank", "You must give a rating"]
  },
}
```

