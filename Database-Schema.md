[![Screen-Shot-2022-01-18-at-7-34-28-PM.png](https://i.postimg.cc/7L7KJGxX/Screen-Shot-2022-01-18-at-7-34-28-PM.png)](https://postimg.cc/bGyxKvS2)
## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string(255)   | not null, unique      |
| email          | string(255)   | not null, unique      |
| hashedPassword | string.binary | not null              |
| city | string(255) |              |
| authority | int |              |



## Puzzle

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| title       | string(100)  | not null              |
| pieceCount | int         |             |
| image | text         |               |
| description      | text          |  |


* `userId` references `Users` table


## PuzzleInstances 

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| userId | int         |    not null, foreign key         |
| puzzleId | int         |    not null, foreign key           |


* `userId` references `Users` table
* `puzzleId` references `Puzzles` table


## SwapRequests

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId       | int      | not null, foreign key        |
| givePuzzleInstanceId    | int       | not null, foreign key |
| getPuzzleInstanceId    | int       | not null, foreign key |


* `userId` references `Users` table
* `givePuzzleInstanceId` references `PuzzleInstances` table
* `getPuzzleInstanceId` references `PuzzleInstances` table


## PuzzleReviews

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| puzzleId      | int       | not null, foreign key |
| rating      | int       | not null |
| description      | text       | |


* `userId` references `Users` table
* `puzzleId` references `Puzzles` table
