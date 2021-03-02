# Database Schema



## User
| Column Name     | Data Type    | Details      |
|-----------------|--------------|--------------|
| id              | integer      | pk, not null |
| name            | varchar(100) |     null     |
| username        | varchar(50)  | not null     |
| email           | varchar(255) | not null     |
| profile_image   | varchar      |     null     |
| hashed_password | varbinary    | not null     |
| header          | varchar(150) | null         |
| bio             | varchar      | null         |
| broker          | boolean      | not null     |
| dealer          | boolean      | not null     |
| address         | varchar      |     null     |
| city            | varchar      |     null     |
| state           | varchar      |     null     |
| zip             | integer      | null         |
| created_at      | timestamp    | not null     |



## User Comment
| Column Name     | Data Type | Details      |
|-----------------|-----------|--------------|
| id              | integer   | pk, not null |
| broker_id       | integer   | fk, not null |
| user_id         | integer   | fk, not null |
| comment         | varchar   | not null     |
| pinned          | boolean   | not null     |
| created_at      | timestamp | not null     |
| updated_at      | timestamp | not null     |


## Broker Reply
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| id                | integer   | pk, not null |
| user_comment_id   | integer   | fk, not null |
| broker_id         | integer   | fk, not null |
| reply             | varchar   | not null     |
| created_at        | timestamp | not null     |
| updated_at        | timestamp | not null     |


## Make
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| id          | integer      | pk, not null |
| name        | varchar(100) | not null     |
| luxury      | boolean      | not null     |



## Model
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| id          | integer      | pk, not null |
| make_id     | integer      | fk, not null |
| name        | varchar(100) | not null     |




## Style
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| id          | integer     | pk, not null |
| name        | varchar(30) | not null     |




## Trim
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| id          | integer      | pk, not null |
| model_id    | integer      | fk, not null |
| make_id     | integer      | fk, not null |
| style_id    | integer      | fk, not null |
| name        | varchar(100) | not null     |
| doors       | integer      | not null     |
| fuel_type   | varchar      | not null     |
| awd         | boolean      | not null     |
| cylinders   | integer      | not null     |



## Lease Info
| Column Name   | Data Type | Details      |
|---------------|-----------|--------------|
| id            | integer   | pk, not null |
| broker_id     | integer   | fk, not null |
| trim_id       | integer   | fk, not null |
| months        | integer   | not null     |
| miles_yearly  | integer   | not null     |
| money_factor  | float     | not null     |
| residual      | integer   | not null     |
| msrp          | float     | not null     |
| discount      | float     | not null     |
| loyalty       | float     | not null     |
| lease_cash    | float     | not null     |
| conquest      | float     | not null     |
|additional_fees| float     | not null     |
| payment       | float     | not null     |



## Broker Deal
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| id                | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| make_id           | integer   | fk, not null |
| lease_info_id     | integer   | fk, not null |
| fee               | integer   | not null     |
| active_month_year | datetime  | not null     |
| listed            | boolean   | not null     |
| advertise         | boolean   | not null     |
| created_at        | timestamp | not null     |
| updated_at        | timestamp | not null     |

## Broker Deal Notes
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| id                | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| broker_deal_id    | integer   | fk, not null |
| note              | varchar   | not null     |


## Broker Deal Pictures
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| id                | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| broker_deal_id    | integer   | fk, not null |
| picture_url       | varchar   | not null     |


## Deal Alert
| Column Name   | Data Type | Details      |
|---------------|-----------|--------------|
| id            | integer   | pk, not null |
| user_id       | integer   | fk, not null |
| make_id       | integer   | fk, not null |
| model_id      | integer   | fk, not null |
| trim          | varchar   | not null     |