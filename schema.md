## `users`

Note: Might have to use active record for storing user profile images. Can maybe give people a selection of default generated images? 

Note: `username` is optional for signup. However, if the user leaves the input blank, we will assign that user a username. (Most likely will be something like `user323419`, where the number `323419` will be the row that user occupies in our database. 

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 

* index on `username, unique: true`
* index on `email, unique: true` 
* index on `session_token, unique: true` 

## `questions`

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | string | not null |
| `author_id` | integer | not null, indexed, foreign key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 

* index on `author_id` 
* `author_id` is a foreign key referencing the `users` table 

## `answers`

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `author_id` | integer | not null, indexed, foreign_key | 
| `question_id` | integer | not null, indexed, foreign_key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 

* index on `author_id` 
* index on `question_id` 
* `author_id` is a foreign key referencing the `users` table 
* `question_id` is a foreign key referencing the `questions` table 

## `votes` 

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign_key | 
| `question_id` | integer | not null (if `answer_id` is null), indexed, foreign_key |
| `answer_id` | integer | not null (if `question_id` is null), indexed, foreign_key | 
| `vote_type` | integer | not null, either 1 (upvote) or -1 (downvote) | 

* index on `author_id` 
* index on `question_id`
* index on `answer_id` 
* the `author_id` is a foreign key referencing the `users` table 
* the `question_id` is a foreign key referencing the `questions` 
* XOR: either `question_id` must be filled in and `answer_id` must be null, or vice versa 
* `[author_id, question_id]` is unique (one source of truth for votes)
* `[author_id, answer_id]` is unique (one source of truth for votes) 
  

