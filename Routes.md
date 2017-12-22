# Frontend Routes

| Path                               | Component                  | 
| -------------------                |------------------------    |
| "/"                                |  SessionFormContainer      |
|"/home"                             |  HomeContainer             |
|"/destination/:destinationId"       |  DestinationIndexContainer |
|"/host/:userId"                     |  HostDetailContainer       |
|"/profile/:userId"                  |  ProfileContainer          |

#API Endpoints

## HTML API 

### Root 
* `GET /` - loads React web app 

## JSON API

### Session
* `POST /api/session`
* `DELETE /api/session`

### Destinations 
* `GET /api/destinations`
* `GET /api/destinations/:id`

### Hosts 
* `GET /api/hosts`
* `GET /api/hosts/:user_id`
* `POST /api/hosts/`
* `PATCH /api/hosts/:user_id`
* `DELETE /api/hosts/:user_id`

### Reviews 
* `POST /api/reviews`
* `PATCH /api/reviews/:id`
* `DELETE /api/reviews/:id`

### Hostings
* `POST /api/bookings`
* `DELETE /api/bookings/:id`

### Users 
* `POST /api/users` - sign up 
* `GET /api/users/:id`


