
tables: users, posts, likes, comments, blogs.

**Users**

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| id             | integer       | not null, primary key |
| username       | string        |   not null, indexed, unique |
| email          | string        |    not null, indexed, unique |
|password_digest | string        |    not null |
| session_token  | string        |    not null, indexed, unique |
| created_at     | datetime      |    not null |
| updated_at     | datetime      |    not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

**Posts**

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| id             | integer       | not null, primary key |
| author_id       | string        |   not null, indexed, unique, foreign_key |
| blog_id       | string        |   not null, indexed, foreign_key |
| type         | string        |    not null |
|title | string        |    not null |
| body  | string        |    not null |
| created_at     | datetime      |    not null |
| updated_at     | datetime      |    not null |

* author_id references: users
* blog_id references: blogs
* index on author_id, unique: true
* index on blog_id

**Likes**

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| id             | integer       | not null, primary key |
| user_id       | string        |   not null, indexed, unique, foreign_key |
| post_id        | integer        |    not null, indexed, unique, foreign_key |
| created_at     | datetime      |    not null |
| updated_at     | datetime      |    not null |

* user_id references users
* post _id references posts
* index on user_id, uniqueness:true
* index on post_id, uniqueness:true

**Comments**

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| id             | integer       | not null, primary key |
| user_id       | integer        |   not null, indexed, unique, foreign_key |
| post_id        | integer        |    not null, indexed, unique, foreign_key |
| body           | string      |    not null |
| created_at     | datetime      |    not null |
| updated_at     | datetime      |    not null |

* user_id references users
* post _id references posts
* index on user_id, uniqueness:true
* index on post_id, uniqueness:true

**Blogs**

| column name   | data type     | details  |
| ------------- |:-------------:| -----:|
| id             | integer       | not null, primary key |
| user_id       | integer       |   not null, indexed, unique, foreign_key |
| body           | string      |    not null |
| created_at     | datetime      |    not null |
| updated_at     | datetime      |    not null |

* user_id references users
* index on user_id, uniqueness: true
* index on post_id



