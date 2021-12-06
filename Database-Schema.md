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
| name           | string        | not null              |
| description    | text          | not null              |
| features       | text          | not null              |
| imgUrl         | text          |                       |
| reviews        | text          |                       |
| reviewId       | int           | not null, foreign key |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

* `reviewId` references `Reviews` table

## Reviews
| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| rating         | int           | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

* `userId` references `Users` table