```.js
DATABASE SCHEMA

Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique, indexed |
| username        | string    | not null, unique          |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |

* index on email, unique: true
* index on session_token, unique: true
* has_many reservations
* has_many saved_restaurants
* has_many reviews

Reservations

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key, indexed |
| restaurant_id | integer   | not null, foreign key, indexed |
| party-size    | integer   | not null                       |
| date          | date      | not null                       |
| time          | integer   | not null                       |

* index on user_id references users
* index on restaurant_id references restaurants


Restaurants

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| reviewer_id  | integer   | not null, foreign key, indexed |
| address      | string    | not null                       |
| name         | string    | not null, indexed              |
| about        | text      | not null                       |
| cuisine      | string    | not null                       |
| hours        | integer?  | not null                       |
| city         | string    | not null, indexed              |
| phone-number | integer   | not null                       |

* index on reviewer_id references reviewers
* index on name, unique: true
* index on city
* has_many reviews
* has_many saved_by
* has_many reservations


Reviews

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | `integer  | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| rating        | integer?  | not null              |
| review        | text      | not null              |

* user_id references users
* restaurant_id references restaurants

Saved Restaurants

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| restaurant_id | integer   | not null, foreign key, indexed |
| user_id       | integer   | not null, foreign key, indexed |
 
* index on restaurant_id referencing restaurants
* index on user_id referencing users



