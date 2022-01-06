## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | sting         | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string.binary | not null              |

## Servers

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| title       | varchar(100) | not null              |
| description | text         | not null              |
| userId      | int          | not null, foreign key |

## Channels

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| description | text      | not null              |
| userId      | int       | not null, foreign key |
| serverId    | int       | not null, foreign key |


## Messages

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| channelId   | int       | not null, foreign key |
| message     | text      | not null              |
| userId      | string    | not null, foreign key |
| reactionId  | int       | foreign key           |

## Reactions

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| channelId   | int       | not null, foreign key |
| message     | text      | not null              |
| userId      | string    | not null, foreign key |