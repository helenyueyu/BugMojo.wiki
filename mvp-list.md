# MVP List 

Bug Mojo, a Stack Overflow clone, is an application that allows users to post questions and post solutions to questions. 

Note: The bullet points marked **bonus** will only be implemented after all the main features have been completed, and there is still time left. If there is time left, the **bonus** features will be implemented in the order they are listed. 

### 1. Hosting on Heroku (07/03/2019)

### 2. New account creation, login, demo login (07/04/2019 - 2 days) 
* Users can sign up, sign in, log out. 
* Users can use a demo login to try the site. 
* Users can't use certain features without logging in (auth-protected routes) 

### 3. Ask Questions (07/06/2019 - 2 days) 
* logged-in users can post questions 
* logged-in users can edit questions
* logged-in users can delete questions  
* all users can view questions 
* **bonus**: questions have a `category tag` on question creation/edit, which can be used in search 

### 4. Answer Questions (07/07/2019 - 1 day) 
* logged-in users can answer a question 
* logged-in users can edit a question
* logged-in users can delete an answer 
* all users can view the answers associated with a particular question 
* **bonus**: add code snippets 

### 5. Search for Questions (07/09/2019 - 2 days) 
* all users can search for a question 
* **bonus**: questions have an `answered` field, which is a boolean value 

### 6. Upvote/Downvote Answer (07/11/2019 - 2 days) 
* logged-in users can upvote/downvote an answer
* **bonus**: allow users to leave comments on a question 
* **bonus**: **polymorphic upvotes** (upvotes for questions, answers, comments) 

### 7. Production README (07/12/2019 - 0.5 days)  

<hr/>

**Bonus** implementation: 

* `user` profile page 
* sort questions by different dimensions (e.g. `recent` (by date), `upvotes` (by month, by year?), etc.)