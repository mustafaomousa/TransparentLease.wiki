# Database Schema


## State
| Column Name | Data Type   | Details          |
|-------------|-------------|------------------|
| state_id    | integer     | pk, not null     |
| name        | varchar(50) | unique, not null |



## City
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| city_id     | integer     | pk, not null |
| state_id    | integer     | fk, not null |
| name        | varchar(50) | not null     |