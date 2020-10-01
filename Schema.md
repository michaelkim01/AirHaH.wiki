# Postgres Database Schema
## **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| birthdate       | date      | not null                  |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## **housings**
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| host_id      | integer   | not null, indexed, foreign key |
| address      | string    | not null, indexed, unique      |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
| *housing_type| string    | not null, indexed              |
| bedrooms     | integer   | not null, indexed              |
| beds         | integer   | not null, indexed              |
| baths        | integer   | not null, indexed              |
| guests       | integer   | not null, indexed              |
| price        | integer   | not null, indexed              |

*housing type will only include [Entire place, Private room, Shared room].

## **bookings**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| date        | integer   | not null, unique to housing_id |
| housing_id  | integer   | not null, indexed, foreign key |
| guest_id    | integer   | not null, indexed, foreign key |
| start_date  | integer   | not null, indexed              |
| end_date    | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## **reviews**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| **author_id | integer   | not null, indexed, foreign key |
| housing_id  | integer   | not null, indexed, foreign key |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

**author of review should be unique per housing