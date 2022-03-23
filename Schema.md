# Database Schema
## `users`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| fname | string | not null |
| lname | string | not null |
| email | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* has many groups, through memberships 
* has many events, through attendances
* has many interests



