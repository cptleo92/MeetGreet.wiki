# Database Schema
Note: all tables will have timestamps (created at, updated at)
## `users`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| fname | string | not null |
| lname | string | not null |
| location | string | 
| birthdate | date |
| description | text |
| email | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
* has many groups, through memberships 
* has many events, through attendances
* has many hostings
* has many topics
* has many posts
* profile picture hosted on AWS
* index on email, unique: true

## `groups`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| title | string | not null, unique |
| public | boolean | not null, default: true|
| location | string | 
| city | string | 
| state | string | 
| country | string | 
| description | text | not null |
* has many members, through memberships
* has many events
* has many posts
* has many topics
* profile picture and photos, hosted on AWS
* index on title, unique: true

## `memberships`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| member_id | integer | not null, foreign key |
| group_id | integer | not null, foreign key |
| organizer | boolean | not null, default: false |
* join table for users, groups
* belongs to user
* belongs to group
* index on member_id, group_id, unique: true

## `events`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| group_id | integer | not null, foreign key |
| host_id | integer | not null, foreign key |
| title | string | not null |
| description | text | not null |
| location | string | not null |
| city | string | 
| state | string | 
| country | string | 
| start_time | datetime | not null |
| end_time | datetime | not null |
| public | boolean | not null, default: false |
| capacity | integer |
* has many attendees, through attendances
* has many topics
* belongs to group
* has one host
* index on group_id, host_id, title, start_time

## `attendances`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| attendee_id | integer | not null, foreign key |
| event_id | integer | not null, foreign key |
* join table for users, events
* belongs to user
* belongs to event
* index on attendee_id, event_id, unique: true

## `topics`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null, unique |
| topicable_id | integer | not null |
| topicable_type | string | not null |
* belongs to events, polymorphic 
* belongs to groups, polymorphic
* belongs to users, polymorphic 
* index on topicable_id, topicable_type

## `posts`
|Name | Data Type | Details |
|-----|-----------|---------|
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| body | text | not null |
| parent_id | integer | null if top-level comment |
| postable_id | integer | not null |
| postable_type | string | not null |
* belongs to group, polymorphic
* belongs to event, polymorphic
* belongs to author (user)
* index on postable_id, postable_type, author_id, parent_id



