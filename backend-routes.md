# **Backend Routes**

## HTML

* `GET/StaticPagesController#root`
<br />

## API Endpotints

### `users`
* `POST /api/users` - sign up
* `GET/api/users/:id`- user's show page, returns the user's information
<br />

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
<br />

### `connections`
* `POST /api/connections/connecter_id` - connect with another user
* `DELETE /api/connections/:id` - disconnect with a specific user
<br />

### `posts`
* `GET /api/posts/` - list all posts
* `GET /api/posts/:id` - get a specific post
* `POST /api/posts` - create a new post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - delete a post
<br />

### `comments`
* `POST /api/comments` - create a new comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment
<br />

### `likes`
* `POST /api/likes` - like a post/comment
* `DELETE /api/likes/:id` - unlike a post/comment