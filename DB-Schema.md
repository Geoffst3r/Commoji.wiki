## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string(255)   | not null, unique      |
| email          | string(255)   | not null, unique      |
| hashedPassword | string.binary | not null              |

## Servers

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| title       | string(100)  | not null              |
| description | text         | not null              |
| userId      | int          | not null, foreign key |

* `userId` references `Users` table

## Channels

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| description | text      | not null              |
| userId      | int       | not null, foreign key |
| serverId    | int       | not null, foreign key |

* `userId` references `Users` table
* `serverId` references `Server` table

## Messages

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| channelId   | int       | not null, foreign key |
| message     | text      | not null              |
| userId      | int       | not null, foreign key |
| reactionId  | int       | foreign key           |

* `userId` references `Users` table
* `channelId` references `Channel` table
* `ReactionId` references `Reaction` table

## Reactions

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| messageId   | int       | not null, foreign key |
| reaction    | text      | not null              |
| userId      | int       | not null, foreign key |

* `userId` references `Users` table
* `channelId` references `Channels` table