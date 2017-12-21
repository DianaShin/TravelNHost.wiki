# Sample State

```
{
  entities: {
    session: {
      currentUser: {
        id: 1,
        username: "ayoung0131"
      },
    },
    destinations: {
      1: {
        id: 1,
        name: Istanbul,
        country: Turkey,
        lat: 41.0082, 
        long 28.9784,
        hosts: ["Aydin", "Merve", "Mustafa", "Nilufer"],
        visitors: ["Alice", "Bob", "Christina"],
        image_url: "example.com/abc",
      },
      2: {
        id: 2,
        name: Fez,
        country: Morocco,
        lat: 37.7879217,
        long -122.4409499,
        hosts: ["Mohammad", "Khadija", "Ahmad", "Basma"],
        visitors: ["Monica", "Chandler", "Joey"],
        image_url: "example.com/xyz",
      }
      3: {
        id: 3,
        name: Dubrovnik,
        country: Croatia,
        lat: 42.6507,
        long 18.0944,
        hosts: ["Milan", "Dario", "Luka"],
        visitors: ["Rachel", "Ross", "Phoebe"]
        image_url: "example.com/xyz",
      }
    },
    hostDetail: {
      id: 1,
      name: "Nilufer",
      imageUrl: "nilufer.jpeg",
      bio: "Hi, I'm Nilufer. I love meeting new people and showing them around Istanbul.",
      bioId: 1,
      requestForm: {
        beginDate: "03-15-2018",
        endDate: "03-17-2018",
        numTravelers: 2,
        hostId: 1,
        guestId: 7,
        errors: []
      },
      reviews: {
        1: {
          guestId: 4,
          guestName: "Eddie",
          guestImageUrl: "eddie.png",
          hostId: 1,
          body: "Nilufer should me all around the city... "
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
    errors: [],
}
```
