
# Users

| Column Name             | Data Type             | Details                   |
| -------------------     |--------------------   | --------------------      |
| id                      | integer               | not null, primary key     |
| username                | string                | not null, indexed, unique |
| pasword_digest          | string                | not null                  |
| session_token           | string                | not null, indexed, unique |
