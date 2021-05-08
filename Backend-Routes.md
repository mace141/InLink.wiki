# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

### `users`
* `GET /api/users/:id` - fetches user's information (for profile page, post, or comment)
* `POST /api/users` - adds user to database after signup
* `PATCH /api/users` - updates user information
* `DELETE /api/users` - deletes user account (cannot delete demo user, but can delete new user)

### `experiences`
* `GET /api/experiences` - fetches experiences for the current profile page (filtered by `data`/`params`)
* `POST /api/experiences` - adds user experience (must be on current user's profile)
* `PATCH /api/experiences/:id` - updates user experience (must be on current user's profile)
* `DELETE /api/experiences/:id` - deletes user experience (must be on current user's profile)

### `education`
* `GET /api/education` - fetches education for the current profile page (filtered by `data`/`params`)
* `POST /api/education` - adds user education (must be on current user's profile)
* `PATCH /api/education/:id` - updates user education (must be on current user's profile)
* `DELETE /api/education/:id` - deletes user education (must be on current user's profile)

### `posts`
* `GET /api/posts` - fetches relevant posts (user's feed or activity)
* `GET /api/posts/:id` - fetches post information (only if post has Image - post will render as modal)
* `POST /api/posts` - adds post created by user 
* `PATCH /api/posts/:id` - edits post 
* `DELETE /api/posts/:id` - deletes post 

### `comments`
* `GET /api/comments` - fetches relevant comments (for post or comment)
* `POST /api/comments` - adds comment to post (comment or reply)
* `PATCH /api/comments/:id` - edits comment 
* `DELETE /api/comments/:id` - deletes comment 

### `likes`
* `POST /api/likes` - adds like to post or comment
* `DELETE /api/likes` - removes like from post or comment

### `connections`
* `GET /api/` - fetches user's connections
* `POST /api/` - creates connection request
* `DELETE /api/` - removes/rejects connection