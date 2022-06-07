![pquora_db](https://user-images.githubusercontent.com/94598069/172266425-efb9d0ca-3f93-4a63-947c-420b16193610.jpg)

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userName      | string(4, 30) | unique, not null |
| email         | string(255)   | unique, not null |
| hashedPassword| string(255)   | not null |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |


## `questions table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| content       | text          | not null |
| ownerId       | integer       | foreign key, not null |
| tagId         | integer       | foreign key, not null |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |
* `ownerId` references `users` table
* `tagId` references `tags` table


## `answers table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| answer        | text          | not null |
| userId        | integer       | foreign key, not null |
| questionId    | integer       | foreign key, not null |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |
* `userId` references `users` table
* `questionId` references `questions` table


## `tags table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| tagName       | string(20)    | unique, not null |
| createdAt     | datetime      | not null |
| updatedAt     | datetime      | not null |



