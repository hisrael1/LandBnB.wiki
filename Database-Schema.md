## Users
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id | int  | primary_key, not null, unique?, indexed? |
| email  | string  | not_null, unique, why do I need email if I already have id? |
| first_name  | string  | not_null |
| last_name  | string  | not_null |
| password_digest  | string  | not_null |
| session_token  | string  | not_null, unique, indexed |
| created_at  | datetime  | not_null |
| updated_at  | datetime | not_null |
* index on `email` and maybe `id`, unique: true
* index on `first_name`, `last_name` (refresh yourself on what this is doing?)
* index on `email`, `session_token`, unique: true
* has_many `listings`
* has_many `bookings`
* has_many `reviews`

## Bookings
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id | int  | primary_key, not null |
| check_in_date  | datetime  | not_null |
| check_out_date  | datetime | not_null |
| num_guests  | int  | not_null |
| guest_id  | string  | not_null, indexed, unique?, foreign_key |
| listing_id  | string  | not_null, indexed, unique?, foreign_key |
| price  | float  | not_null |
| created_at  | datetime  | not_null |
| updated_at  | datetime | not_null |
* can I omit price since I already have an association with listings?
* index on `guest_id`, `listing_id`
* `guest_id` references `Users`
* `listing_id` references `Listings`
* belongs_to `user`
* belongs_to `listing`


## Listings
| column name | data type | details |
| ------------- | ------------- | ------------- |
| id | int  | primary_key, not null, unique? |
| host_id | int  | foreign_key, not null, unique?, indexed |
| address  | string  | not_null, indexed, unique?(why would a loc be unique? Should this be multiple things to make search filtering easier? is it just a unique index? |
| num_beds  | int | not_null |
| max_num_guests  | int  | not_null |
| description  | string (or text/body?) | not_null |
| price | float (or int?) | 
| created_at  | datetime  | not_null |
| updated_at  | datetime | not_null |
* Should I also have a check in and check out date? should I have a guest id? or is that already taken care of by the joins table? 
* Should I add city and state, or is address enough?
* Do I need an available days section?
* index on `host_id` and `address` 
* `host_id` references `users`
* belongs_to `host`

## Reviews 
| column name | data type | details |
| ------------- | ------------- | ------------- |
| id | int  | primary_key, not null, unique? |
| listing_id | int  | foreign_key, not null, indexed, unique? |
| guest_id | int  | foreign_key, not null, indexed, unique? |
| rating | int | not_null |
| body | text | not_null |
| cleanliness | int | not_null |
| communication | int | not_null |
| address | string | not_null (Do I need this? Isn't this already joined?) |
| check_in_date | datetime | not_null |
| accuracy | int | not_null (What even is accuracy referring to?|
| value | int | not_null |
| created_at  | datetime  | not_null |
| updated_at  | datetime | not_null |
* can I omit check-in since I have relations? I should really review how to determine whether or not to make backend routes for things.
* index on `listing_id`, `guest_id`
* `listing_id` references `listings`
* `guest_id` references `guests`
* belongs_to `guest`
* belongs_to `listing`

