
## Users

| Column Name             | Data Type             | Details                             |
| -------------------     |--------------------   | --------------------                |
| id                      | integer               | not null, primary key               |
| username                | string                | not null, indexed, unique           |
| pasword_digest          | string                | not null                            |
| session_token           | string                | not null, indexed, unique           |
| destination_id          | integer               | optional, true                      |
| first_name              | string                | not null                            |
| lat                     | float                 | not null                            |
| long                    | float                 | not null                            |
| last_name               | string                | not null                            |
| isHost                  | boolean               | default: true                       |
| my_travel_plans(hostings_id | array             | optional, true                      |
| my_guests(hostings_id)      | array             | optional, true                      |
| hostRating              | integer               | optional, true                      |
| paperClipAttachment     | string                |                                     |
| gender                  | string                | not null, inclusive [male, female]  |
| age                     | integer               | not null                            |
| about                   | text                  | not null                            |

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
| host_ids                | array                 |                                     |

## Hostings 
| Column Name             | Data Type             | Details                                           |
| -------------------     |--------------------   | --------------------                              |
| id                      | integer               | not null, primary key                             |
| hostId                  | integer               | not null, foreign key (references users), indexed |
| guestId                 | integer               | not null, foreign key (references users), indexed |
| destinationId           | integer               | not null, foreign key (references users), indexed |
| startDate               | date                  | not null                                          | 
| endDate                 | date                  | not null                                          | 
| status                  | string                | not null, inclusive [pending, accepted, declined], default: pending| 

## Reviews 
| Column Name             | Data Type             | Details                                           |
| -------------------     |--------------------   | --------------------                              |
| id                      | integer               | not null, primary key                             |
| hostId                  | integer               | not null, foreign key (references users), indexed |
| guestId                 | integer               | not null, foreign key (references users), indexed |
| rating                  | integer               | not null                                          | 
| body                    | text                  | not null                                          |
