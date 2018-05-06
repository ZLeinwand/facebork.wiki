# Database Schema
### 4 Total Tables
### Users, Posts, Comments plus a Friends join table

## Users

| Column Name     | Data Type   |  Details                 |
|-----------------|:-----------:|--------------------------|
| id              |             | not null, primary key    |
| Name            |string       | not null                 |
| email           |string       | not null, unique         |
| password_digest |string       | not null                 |
| session_token   |string       | not null, indexed, unique|
| avi_url         |string       | indexed                  |
| bio             |text         |                          |
| timestamps      |datetime     | not null                 |