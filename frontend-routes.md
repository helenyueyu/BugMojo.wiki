# Frontend Routes 

The organization of the app is as follows: 

* `Root`
  * `App`
    * `Search Bar` (where users can type a question, search for a user, etc.)
    * (main component here) 
    * `Footer` (Bug Mojo logo, etc.) 

The following routes, defined in `App`, will render the main component between the Search Bar and the Footer. 

* `/`
  * `RecentQuestions` (this is where the most recently posted questions will be posted)
* `/signup`
  * `SessionForm` 
* `/login`
  * `SessionForm` 
* `/users/:userId`
  * `Summary` (this component will render statistics for the user, such as): 
    * `Answers`
    * `Questions` 
    * `Reputation` (probably will not implement)
    * `Tags` (probably will not implement) 
    * `Badges` (probably will not implement) 
* `/questions`
  * `Questions` (this component will render a list of questions, with each component rendering a `QuestionItem`)
* `/questions/:questionId` 
  * `QuestionItem` (this component will render a single question). This component will render:  
    * `Upvote` (component that displays number of upvotes for the question)
    * `CodeSnippet` (component that displays a code snippet for a question) 
    * `Tags` (might not implement) 
    * `Answers` (this component will render a list of `AnswerItem`s.
  * `AnswerItem` (this component will render a single answer to a question). 
    * `Upvote` 
    * `CodeSnippet` 