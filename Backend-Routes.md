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

## `events`
* `GET /api/events` - Returns all events (filtered if applicable)
* `GET /api/events/:id` - Returns single event with param of :id
* `DELETE /api/events/:id` - Delete event with param :id
* `PATCH /api/events/:id` - Update event info

## `posts`
* `GET /api/posts/:id` - Return a post
* `DELETE /api/posts/:id` - Delete a post
* `PATCH /api/posts/:id` - Edit a post
* `POST /api/posts` - Create a post 

## `topics`
* `GET /api/topics` - Return all topics
* `POST /api/topics` - Create a topic
