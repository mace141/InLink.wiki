# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

`users`
* `GET /api/users` - fetches users' information
* `POST /api/users` - adds user to database after signup
* `PATCH /api/users` - updates user information
* `DELETE /api/users` - deletes user account (cannot delete demo user, but can delete new user)

`experiences`
* `GET /api/users/:userId/experiences` - fetches experiences for the current user's show page
* `POST /api/users/:userId/experiences` - adds user experience (must be current user on their own profile)
* `PATCH /api/experiences/:id` - updates user experience (must be current user on their own profile)
* `DELETE /api/experiences/:id` - deletes user experience (must be current user on their own profile)

* `GET /api/`
* `POST /api/`
* `PATCH /api/`
* `DELETE /api/`