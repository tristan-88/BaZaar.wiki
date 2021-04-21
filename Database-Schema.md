# **DATABASE SCHEMA**


# ***Users***
| Column Name    | Data Type     | Details                   |
|----------------|---------------|-----------------------    |
| id             | integer          | *Non-Nullable*, `Primary Key` |
| username       | string(45)    | *Non-Nullable*              |
| email          | string(75)    |                           |
| profile_picture    | string(50) | *Nullable*                 |
| server_id      | integer   | *Non-Nullable*, `Foreign Key`                          |
| hashedPassword | string(255)| *Non-Nullable*                |

# ***Users Servers***
| Column Name| Data Type | Details |
| -----------|-----------|---------|
| server_id  | integer   | *Non-Nullable*, `Foreign Key`|
| user_id    | integer   | *Non-Nullable*, `Foreign Key`|

# ***Servers***
| Column Name | Data Type | Details |
|-------------|-----------|---------|
|id  | Integer | *Non-Nullable*, `Primary Key`|
|channel_id | Integer | *Non-Nullable*, `Foreign Key`

# ***Channels***
|Column Name | Data Type | Details |
|------------|-----------|---------|
|id | Integer | *Non-Nullable* `Primary Key` |
|chat_id | Integer | *Non-Nullable*, `Foreign Key` |

# ***Chat Messages***
| Column Name | Data Type | Details |
| ------------| ---------| ---------|
| id | Integer | *Non-Nullable*, `Primary Key` |
| content | text | *Non-Nullable* |
| time_stamp | Date | *Non-Nullable* |
| user_id | Integer | *Non-Nullable*, `Foreign Key`|
| photo_id | Integer | *Non-Nullable*, `Foreign Key` |
| channel_id | Integer | *Non-Nullable*, `Foreign Key`

# ***Photos***
| Column Name | Data Type | Details |
| -----------|-----------|----------|
| id | Ineger | `Primary Key` |
| photo_url | String | *Non-Nullable*