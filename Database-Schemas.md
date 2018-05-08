# Database Schema
### 4 Total Tables
### Users, Posts, Comments plus a Friends join table

## Users

| Column Name     | Data Type   |  Details                 |
|-----------------|:-----------:|--------------------------|
| id              | integer     | not null, primary key    |
| Name            | string      | not null                 |
| email           | string      | not null, unique         |
| password_digest | string      | not null                 |
| session_token   | string      | not null, indexed, unique|
| avi_url         | string      | indexed                  |
| timestamps      | datetime    | not null                 |


## Posts

| Column Name     | Data Type   |  Details                 |
|-----------------|:-----------:|--------------------------|
| id              | integer     | not null, primary key    |
| author_id       | integer     | not null, indexed        |
| wall_id         | integer     | not null, indexed        |
| body            | text        | not null                 |
| timestamps      | datetime    | not null                 |

## Comments

| Column Name     | Data Type   |  Details                 |
|-----------------|:-----------:|--------------------------|
| id              | integer     | not null, primary key    |
| author_id       | integer     | not null                 |
| post_id         | integer     | not null, indexed        |
| body            | text        | not null                 |
| timestamps      | datetime    | not null                 |

## Friends Join Table

| Column Name     | Data Type   |  Details                 |
|-----------------|:-----------:|--------------------------|
| id              | integer     | not null, primary key    |
| friend_one_id   | integer     | not null                 |
| friend_two_id   | integer     | not null                 |
| status          | string      |                          |
| timestamps      | datetime    | not null                 |


indexed on: [friend_one_id, friend_two_id], unique: true
## Bio Table

| Column Name         | Data Type   |  Details                 |
|---------------------|:-----------:|--------------------------|
| id                  | integer     | not null, primary key    |
| user_id             | integer     | not null, indexed, unique|
| birthplace          | string      |                          |
| resides             | string      |                          |
| job_title           | string      |                          |
| relationship_status | string      |                          |
| owners_name         | string      |                          |
| breed               | string      |                          |
| fav_toy             | string      |                          |