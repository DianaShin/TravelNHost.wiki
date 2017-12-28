
## Users

| Column Name             | Data Type             | Details                             |
| -------------------     |--------------------   | --------------------                |
| id                      | integer               | not null, primary key               |
| username                | string                | not null, indexed, unique           |
| pasword_digest          | string                | not null                            |
| session_token           | string                | not null, indexed, unique           |
| first_name              | string                | not null                            |
| last_name               | string                | not null                            |
| location                | string                | not null                            |
| isHost                  | boolean               | default: false                      |
| hostRating              | integer               |                                     |
| imageUrl                | string                |                                     |
| gender                  | string                | not null, inclusive [male, female]  |
| age                     | integer               | not null                            |
| about                   | text                  | not null                            |
| photos                  |                       | will probably end up taking this out|

*photos refer to the photos that a user can upload to include in his/her profile. The imageUrl is for the user's profile picture. 

## Destinations
| Column Name             | Data Type             | Details                             |
| -------------------     |--------------------   | --------------------                |
| id                      | integer               | not null, primary key               |
| name                    | string                | not null                            |
| country                 | string                | not null                            | 
| lat                     | float                 | not null                            |
| long                    | float                 | not null                            |
| hero_image_url          | string                | not null                            | 
| host_ids                | array                 | is this necessary?                  |

## Hostings 
| Column Name             | Data Type             | Details                                           |
| -------------------     |--------------------   | --------------------                              |
| id                      | integer               | not null, primary key                             |
| hostId                  | integer               | not null, foreign key (references users), indexed |
| guestId                 | integer               | not null, foreign key (references users), indexed |
| startDate               | date                  | not null                                          | 
| endDate                 | date                  | not null                                          | 
| status                  | string                | not null, inclusive [pending, accepted, declined], default: pending| 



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
 
