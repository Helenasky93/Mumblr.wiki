# Backend routes

## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints

## **`sessions`**
* `POST /api/session` creates a new session.
* `DELETE /api/session` deletes the session.

## **`users`**
* `GET /api/users` returns data for all users.
* `GET /api/users/:user_id` returns data for one user, including all their posts.
* `POST /api/users` creates a new user.
* `DELETE /api/users/:user_id` deletes user and their posts.

## **`posts`**
* `GET /api/posts` returns data for all posts.
* `GET /api/posts/:post_id` returns data for one post.
* `POST /api/posts` creates a new post.
* `PATCH /api/posts/:post_id` edit a post.
* `DELETE /api/posts/:post_id` deletes post.

## **`comments`**
* `GET /api/:post_id/comments` returns data for all comments.
* `POST /api/:post_id/comments` creates a comment.
* `DELETE /api/:post_id/comments/:comment_id` deletes comment.

## **`likes`**
* `POST /api/:post_id/likes` like a post.
* `DELETE /api/:post_id/likes` unlike a post.
* `GET /api/:post_id/likes` returns the like count of a post.









