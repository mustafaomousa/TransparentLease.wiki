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



## Broker Reply
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| broker_reply_id   | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| broker_comment_id | integer   | fk, not null |
| reply             | varchar   | not null     |
| created_at        | timestamp | not null     |
| updated_at        | timestamp | not null     |


## Broker
| Column Name     | Data Type    | Details      |
|-----------------|--------------|--------------|
| broker_id       | integer      | pk, not null |
| name            | varchar(100) | not null     |
| username        | varchar(50)  | not null     |
| email           | varchar(255) | not null     |
| hashed_password | varbinary    | not null     |
| dealer          | boolean      | not null     |
| address         | varchar      | null         |
| city_id         | integer      | fk, null     |
| state_id        | integer      | fk, null     |
| zip             | integer      | null         |
| profile_image   | varchar      | null         |
| header          | varchar(150) | null         |
| bio             | varchar      | null         |
| created_at      | timestamp    | not null     |



## User
| Column Name     | Data Type    | Details      |
|-----------------|--------------|--------------|
| user_id         | integer      | pk, not null |
| username        | varchar(50)  | not null     |
| email           | varchar(255) | not null     |
| profile_image   | varchar      | not null     |
| hashed_password | varbinary    | not null     |
| header          | varchar(150) | null         |
| bio             | varchar      | null         |
| created_at      | timestamp    | not null     |



## User Comment
| Column Name     | Data Type | Details      |
|-----------------|-----------|--------------|
| user_comment_id | integer   | pk, not null |
| broker_id       | integer   | fk, not null |
| user_id         | integer   | fk, not null |
| comment         | varchar   | not null     |
| pinned          | boolean   | not null     |
| created_at      | timestamp | not null     |
| updated_at      | timestamp | not null     |



## Broker Reply
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| broker_reply_id   | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| broker_comment_id | integer   | fk, not null |
| reply             | varchar   | not null     |
| created_at        | timestamp | not null     |
| updated_at        | timestamp | not null     |




## Make
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| make_id     | integer      | pk, not null |
| name        | varchar(100) | not null     |
| luxury      | boolean      | not null     |



## Model
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| model_id    | integer      | pk, not null |
| make_id     | integer      | fk, not null |
| name        | varchar(100) | not null     |




## Style
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| style_id    | integer     | pk, not null |
| name        | varchar(30) | not null     |




## Trim
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| trim_id     | integer      | pk, not null |
| model_id    | integer      | fk, not null |
| make_id     | integer      | fk, not null |
| style_id    | integer      | fk, not null |
| name        | varchar(100) | not null     |
| doors       | integer      | not null     |
| awd         | boolean      | not null     |
| cylinders   | integer      | not null     |



## Lease Info
| Column Name   | Data Type | Details      |
|---------------|-----------|--------------|
| lease_info_id | integer   | pk, not null |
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
| conquest      | float     | not_null     |
| payment       | float     | not_null     |



## Broker Deal
| Column Name       | Data Type | Details      |
|-------------------|-----------|--------------|
| broker_deal_id    | integer   | pk, not null |
| broker_id         | integer   | fk, not null |
| make_id           | integer   | fk, not null |
| lease_info_id     | integer   | fk, not null |
| fee               | integer   | not null     |
| active_month_year | datetime  | not null     |
| listed            | boolean   | not null     |
| advertise         | boolean   | not null     |
| created_at        | timestamp | not null     |
| updated_at        | timestamp | not null     |




## Deal Alert
| Column Name   | Data Type | Details      |
|---------------|-----------|--------------|
| deal_alert_id | integer   | pk, not null |
| user_id       | integer   | fk, not null |
| make_id       | integer   | fk, not null |
| model_id      | integer   | fk, not null |
| trim          | varchar   | not null     |