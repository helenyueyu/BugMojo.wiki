# Backend Routes 

## HTML
* `GET / StaticPagesController#root`

## API Endpoints 
### `users` 
* `GET /api/users/:id` - get to the profile page 
* `POST /api/users` - sign up 

### `session` 
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### `questions` 
* `GET /api/questions` - returns all questions
* `GET /api/questions/:id` - returns a specific question (by id) and all answers associated with that question (maybe two top-level keys, `question` and `answers` - where answers is a **hash of objects**, with the id being the outer key). For example: 
```
{
  questions: ..., 
  answers: {1: {answer object 1}, 2: {answer object 2}, ...}
}
``` 
   * Under the `questions` top-level key will nest information about `title`, `upvotes`, etc. 
   * For each answer object nested inside the array that associated with the `answers` top-level key will be information about the answer itself, `upvotes`, `code snippet`, etc. 
* `POST /api/questions` - creates a new question 
* `PATCH /api/questions/:id` - edit a question 
* `DELETE /api/questions/:id` - delete a question 


