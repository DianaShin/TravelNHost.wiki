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
    reviews: [
      {
        host_id: 1,
        hostname: "Tartine",
        user: {
          username: "lord_of_the_fries",
          id: 6
        },
        review_text: "Mario should me all around the old city... ",
        rating: 5,
        photos: [
          {
            id: 3
            url: "example.com/abc"
          }
        ]
      }
    ],
    errors: [],
}
```

```{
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
  reviews: [
    {
      host_id: 1,
      hostname: "Tartine",
      user: {
        username: "lord_of_the_fries",
        id: 6
      },
      review_text: "Mario should me all around the old city... ",
      rating: 5,
      photos: [
        {
          id: 3
          url: "example.com/abc"
        }
      ]
    }
  ],
  errors: [],
}
```