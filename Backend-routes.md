# Backend routes

## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints

##
## **`users`**
* `GET /api/users` returns data for all users.
* `GET /api/users/:user_id` returns data for one user, including all their posts.
* `POST /api/users` creates a new user.
* `DELETE /api/users/:user_id` deletes user and their posts.

## **`posts`**
* `GET /api/posts` returns data for all posts.
* `GET /api/posts/:post_id` returns data for one post.
* `POST /api/posts` creates a new post.
* `DELETE /api/posts/:post_id` deletes post.




