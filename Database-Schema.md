<a href="https://ibb.co/nrBcn2D"><img src="https://i.ibb.co/fM9pnRC/db-Schema7-15.png" alt="db-Schema7-15" border="0"></a>

# Database Schema

***
## `users`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| email      | string    | not null, indexed, unique |
| firstName  | string    | not null |
| lastName   | string    | not null |
| username   | string    | not null, unique |
| hashedPassword | string    | not null |
| balance    | string    | not null |
| createdAt | datetime  | not null | 
| updatedAt | datetime  | not null | 

* index on `email, unique: true`

***

## `transactions`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| userId     | integer   | not null, fk |
| symbol     | string    | not null | 
| shares     | int       | not null | 
| time       | datetime  | not null |
| createdAt  | datetime  | not null | 
| updatedAt  | datetime  | not null | 

* `userId` references `users` table
***

## `watches`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| userId     | integer   | not null, fk |
| symbol     | string    | not null | 
| createdAt  | datetime  | not null | 
| updatedAt  | datetime  | not null | 

* `userId` references `users` table