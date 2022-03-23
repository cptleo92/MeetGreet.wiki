## `root`
* `GET '/'` - Splash page

## `users`
* `GET /api/users/:id` - Return user info
* `POST /api/users` - Create a new user account
* `PATCH /api/users/:id` - Update user info 

## `session`
* `POST /api/session` - New session (log in)
* `DELETE /api/session` - Delete session (log out) 

## `groups`
* `GET /api/groups` - Returns all groups (filtered if applicable)
* `GET /api/groups/:id` - Returns single group with param of :id
* `POST /api/groups/` - Create a new group
* `DELETE /api/groups/:id` - Delete group with param :id
* `PATCH /api/groups/:id` - Update group info
* `GET /api/groups/:id/users/` - Returns all members of a group

## `events`
* `GET /api/events` - Returns all events (filtered if applicable)
* `GET /api/groups/events` - Return all events belonging to a group
* `GET /api/events/:id` - Returns single event with param of :id
* `POST /api/groups/:id/events/` - Create a new event under a group
* `DELETE /api/events/:id` - Delete event with param :id
* `PATCH /api/events/:id` - Update event info
* `GET /api/events/:id/users/` - Returns all attendees of an event

## `posts`
* `GET /api/posts/:id` - Return a post
* `DELETE /api/posts/:id` - Delete a post
* `PATCH /api/posts/:id` - Edit a post
* `POST /api/groups/:id/posts` - Create a post under a group
* `POST /api/events/:id/posts` - Create a post under an event
* `GET /api/groups/:id/posts` - Return all posts from a group
* `GET /api/events/:id/posts` - Return all posts from an event
* `GET /api/users/:id/posts` - Return all posts by a user

## `topics`
* `GET /api/topics` - Return all topics
* `POST /api/topics` - Create a topic
* `GET /api/users/:id/topics` - Return all topics from a user
* `GET /api/groups/:id/topics` - Return all topics from a group
* `GET /api/events/:id/topics` - Return all topics from an event
