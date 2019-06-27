### `users`


| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 


### `questions`

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | string | not null |
| `user_id` | integer | not null, indexed, foreign key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 


### `answers`

| column name   | data type     | details |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `upvotes` | integer | not null | 
| `user_id` | integer | not null, indexed, foreign_key | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 