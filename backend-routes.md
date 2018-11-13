## HTML 
* `GET / StaticPagesController#root`

## API Endpoints 
### `users`
* `GET /api/users/:id` - returns information for single user 
* `POST /api/users` - create new user 
### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 
### `posts`
* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns post 
* `POST /api/posts` - creates a post 
* `PATCH /api/posts/:id` - edit a post 
* `DELETE /api/posts/:id` - remove a post 
### `comments`
* `GET /api/posts/:id/comments` - returns relevant comments for post
* `GET /api/posts/:id/comments/:id` - returns comment 
* `POST /api/posts/:id/comments` - creates a comment 
* `PATCH /api/posts/:post_id/comments/:comment_id` - edit a comment 
* `DELETE /api/posts/:post_id/comments/:comment_id` - remove a comment
### `likes` 
* `POST /api/posts/:post_id/likes` - like a post 
* `DELETE /api/posts/:post_id/likes/:like_id` - unlike a post 
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes/like_id` - unlike a comment 
### `follows`
* `POST /api/users/:user_id/follows`- follow a user 
* `DELETE /api/users/:user_id/follows` - unfollow a user 