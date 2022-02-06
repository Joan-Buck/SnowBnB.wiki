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
| latitude | decimal    | not null |
| longitude | decimal    | not null |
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
| latitude | decimal    | not null |
| longitude | decimal    | not null |
| name        | string (255)   |   not null   |
| snowLevel        | string (100)   |   not null   |
| downhillSkiing        | boolean  |   not null   |
| nordicSkiing        | boolean  |   not null   |
| snowboarding        | boolean  |   not null   |
| apresSki        | boolean  |   not null   |
| snowShoeing        | boolean  |   not null   |
| resortURL        | string (255)   |      |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |              |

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


## spotImages
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| spotId           | integer   | not null, foreignkey      |
| url           | text   | not null      |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |

## resortImages
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| resortId           | integer   | not null, foreignkey      |
| url           | text   | not null      |
| created_at      | timestamp  | not null              |
| updated_at      | timestamp  | not null              |
