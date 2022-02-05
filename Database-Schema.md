## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| email        | string    | not null, unique      |
| username        | string    | not null, unique      |
| hashedPassword | string    | not null              |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |


## Spots
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | integer    | not null, foreignKey      |
| address|string(100)    | not null              |
| city | string(100)    | not null              |
| state | string(50)    | not null              |
| country | string(50)    | not null              |
| name | string(255)    | not null              |
| price | decimal    | not null              |
| description | text    | not null |
| bedrooms | integer    | not null |
| bathrooms | integer    | not null |
| guests | integer    | not null |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |


## Reviews
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | integer    | not null, foreignKey      |
| spotId        | integer   |  not null, foreignKey    |
| content        | text   |  not null    |
| rating        | integer   |      |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |

## Resorts
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| spotId        | integer   |  not null, foreignKey    |
| name        | string (255)   |   not null   |
| snowLevel        | string (100)   |   not null   |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |

## Activities
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| resortId        | integer   |  not null, foreignKey    |
| type        | string (255)   |   not null   |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |

## Bookings
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| userId        | integer   |  not null, foreignKey    |
| spotId        | integer   |  not null, foreignKey    |
| startDate     | datetime    | not null                    |
| endDate     | datetime    | not null              |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |


## Images
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| spotId           | integer   | not null, foreignkey      |
| url           | text   | not null      |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |

* `userId` references `Users` table
* `movieId` references `Movies` table

## Genres
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |