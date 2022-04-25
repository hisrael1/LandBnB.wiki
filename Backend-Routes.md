### Home Page
* `GET/` `/StaticPagesController#root`

***
## Users
* `GET` `/api/users/:id` returns info about a specific user (will I ever need to get all the users? I would think only all the listings or all the bookings but never all the users)
* `POST` `/api/users/` creates a new user and sends the form data to the database
* `PATCH` `/api/users/:id` users can update their credentials
* `DELETE` `/api/users/:id` users can delete their account

***
## Sessions
* `POST` `/api/session` login
* `DELETE` `/api/session` logout

***
## Bookings
* `GET` `/api/bookings/:id` returns a specific booking 
* `POST` `/api/bookings/` create a booking
* `PATCH` `/api/bookings/:id` update a booking (maybe tack this on later?)
* `DELETE` `/api/bookings/:id` delete a specific booking
* Will I need to return all the bookings for a specific user by nesting users and bookings or can I take care of this on the front end?

***
## Listings 
* `GET` `/api/listings` returns all listings filtered by a specific criteria
* `GET` `/api/listings/:id` returns a specific listing
* `POST` `/api/listings/:id` create a new listing (host only)
* `PATCH` `/api/listings/:id` update a new listing (host only)
* `DELETE` `/api/listings/:id` delete an existing listings (host only)
* Should I also create backend routes for search terms, check in/out dates, and num guests, or could I take care of that on the front end?
***
## Reviews
Theres no way to do this on the frontend right? Do I need to nest this?
* `GET` `/api/listings/:id/reviews` list all the reviews for a specific listing
* `GET` `/api/listings/:id/reviews/:id` show a specific review 
* `POST` `/api/listings/:id/reviews` create a new review (guest only)
* `DELETE` `/api/listings/:id/reviews/:id` delete a review (guest only) 
* `PATCH` `/api/listings/:id/reviews/:id` (guest only) (feel free to tack this on later)


* How to determine what should be front end routes vs backend routes?