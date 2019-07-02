```js
{
    entities: {
        users: {
            1: {
                id: 1, 
                username: 'Frankie'
            }, 
            2: {
                id: 2, 
                username: 'Phil'
            }, 
            3: {
                id: 3, 
                username: 'Ian'
            }, 
            4: {
                id: 4, 
                username: 'Elliot'
            }
        }, 
        questions: {
            1: {
                id: 1, 
                title: 'Q1',
                body: 'Q1Body', 
                authorId: 1, 
                numVotes: 2, 
                hasUserVoted: 0 
            }, 
            2: {
                id: 2, 
                title: 'Q2', 
                body: 'Q2Body', 
                authorId: 1, 
                numVotes: 0, 
                hasUserVoted: 0 
            }, 
            3: {
                id: 3, 
                title: 'Q3', 
                body: 'Q3Body, 
                authorId: 1, 
                numVotes: 1, 
                hasUserVoted: 0
            }, 
            4: {
                id: 4, 
                title: 'Q4', 
                body: 'Q4Body', 
                authorId: 1, 
                numVotes: 1, 
                hasUserVoted: 0
            }
        }, 
        answers: {
            1: {
                id: 1, 
                body: 'A1', 
                authorId: 1, 
                numVotes: 0, 
                hasUserVoted: 0
            }, 
            2: {
                id: 2, 
                body: 'A2', 
                authorId: 1, 
                numVotes: 0, 
                hasUserVoted: 0 
            }, 
            3: {
                id: 3, 
                body: 'A3', 
                authorId: 1, 
                numVotes: 0, 
                hasUserVoted: 0 
            }
        }
    }, 
    ui: {
        loading: false
    }, 
    errors: {
        login: ['Incorrect username/password'], 
        questionForm: ['Question title cannot be blank', ], 
        answerForm: ['Answer body cannot be blank']
    }, 
    session: { currentUserId: 1 }
}
```