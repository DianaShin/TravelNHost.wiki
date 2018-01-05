# Frontend Routes

| Path                               | Component                  | 
| -------------------                |------------------------    |
| "/"                                |  HomeContainer             |
|"/login"                            |  SessionFormContainer      |
|"/signup"                           |  SessionFormContainer      |
|"/destination/:destinationId"       |  DestinationIndexContainer |
|"/destination/hosts/:userId"        |  HostDetailContainer       |
|"/profile/:userId"                  |  UserDashboardContainer    |

#API Endpoints

### Root 

## HTML API 

* `GET /` - loads React web app 

## JSON API

### Session
* `POST /api/session`  -login user
* `DELETE /api/session` -logout user 

### Destinations 
* `GET /api/destinations/:id` -retrieve single destination

### Hosts 
* `GET /api/destinations/hosts`
* `GET /api/destinations/hosts/:user_id`
* `POST /api/destinations/hosts/`
* `PATCH /api/destinations/hosts/:user_id`
* `DELETE /api/destinations/hosts/:user_id`

### Reviews 
* `POST /api/reviews`
* `PATCH /api/reviews/:id`
* `DELETE /api/reviews/:id`

### Hostings
* `POST /api/hostings`
* `DELETE /api/hostings/:id`

### Users 
* `POST /api/users` - sign up 
* `GET /api/users/:id`


