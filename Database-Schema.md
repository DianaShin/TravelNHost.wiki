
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
