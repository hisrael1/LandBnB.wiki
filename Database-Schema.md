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
* index on email and maybe id, unique: true
* index on first_name, last_name (refresh yourself on what this is doing?)
* index on email, session_token, unique: true
* has_many listings
* has_many bookings
* has_many reviews