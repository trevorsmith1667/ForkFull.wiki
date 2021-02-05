
### Users
* GET /api/users/:id - returns user
* POST /api/users -sign up 

### Session
* POST /api/session -log in 
* DELETE /api/session -log out

### Restaurants
* GET /api/restaurants -returns filtered search results
* GET /api/restaurants/:id -returns a specific restaurant and relevant info
* POST /api/restaurants - creates a new restaurant listing
* DELETE /api/restaurants - removes restaurant listing

### Reservations
* GET /api/reservations/:id -shows pending reservation
* POST /api/reservations - creates a reservation
* PATCH /api/reservations - updates an existing reservation
* DELETE /api/reservations/:id - cancels a pending reservation

### Reviews 
* POST api/reviews - creates new review
* PATCH api/reviews/:id -edit existing review
* DELETE api/reviews/:id - destroys existing review
