# Users
| Column Name | Data Type | Details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| followedId  | integer   | not null, foreign key |