## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string.binary | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

## Spots
| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| name           | string        | not null              |
| description    | text          | not null              |
| features       | text          | not null              |
| price          | int           | not null              |
| photos         | text          |                       |
| rating         | int           | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

* `userId` references `Users` table

## Reviews
| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| spotId         | int           | not null, foreign key |
| cleanliness    | int           | not null              |
| accuracy       | int           | not null              |
| communication  | int           | not null              |
| value          | int           | not null              |
| experience     | text          | not null              |
| imgUrl         | text          |                       |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

* `spotId` references `Spots` table
* `userId` references `Users` table