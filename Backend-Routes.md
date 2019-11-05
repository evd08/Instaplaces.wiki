**users**
* `POST /api/users` - sign up
* `GET /api/users` - returns user's information (id, username, name, email)

**comments**
* `POST /api/posts/:id/comments` - create comment on post
* `DELETE /api/posts/:id/comments/:id` - remove comment on post

**session**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**post**
* `GET /api/posts` - return filtered post
* `GET /api/posts/:id` - return post
* `POST /api/posts` - create post
* `PATCH /api/posts/:id/edit` - edit post
* `DELETE /api/posts/:id` - remove post

**likes** 
* `POST /api/posts/:id/likes` - like a post
* `DELETE /api/posts/:id/likes` - unlike a post

**follows** 
* `POST /api/users/:id/follows` - follow a user
*  `DELETE /api/users/:id/follows` - unfollow a user