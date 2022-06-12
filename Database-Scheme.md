<img width="791" alt="pquora_db" src="https://user-images.githubusercontent.com/94598069/173244029-40504cc8-fdde-4ad6-b892-e67bfbe05d71.png">

## `users table`
| column names  | data type     | details|
| ------------- |:--------------| :------|
| id            | integer       | not null, PK |
| userName      | string(4, 40) | not null, unique |
| email         | string(255)   | not null, unique |
| hashedPassword| string(255)   | not null |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |


## `questions table`
| column names  | data type     | details|
| ------------- |:--------------| :------|
| id            | integer       | not null, PK |
| content       | text          | not null |
| ownerId       | integer       | not null, foreign key |
| tagId         | integer       | foreign key |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |
* `ownerId` references `users` table
* `tagId` references `tags` table


## `answers table`
| column names  | data type     | details|
| ------------- |:--------------| :------|
| id            | integer       | not null, PK |
| content       | text          | not null |
| userId        | integer       | not null, foreign key |
| questionId    | integer       | not null, foreign key |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |
* `userId` references `users` table
* `questionId` references `questions` table


## `tags table`
| column names  | data type     | details|
| ------------- |:--------------| :------|
| id            | integer       | not null, PK |
| tagName       | string(20)    | not null, unique |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |



