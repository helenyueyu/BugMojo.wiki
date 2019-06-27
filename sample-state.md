```js
{
    entities: {
        users: {
            373: {
                id: 373, 
                username: 'frank_the_tank', 
                questionIds: []
            }, 
            599: {
                id: 599, 
                username: 'phil_nye_the_science_guy', 
                questionIds: [1]
            }, 
            44: {
                id: 44, 
                username: 'e_n_l_e_son', 
                questionIds: [2, 3]
            }, 
            521: {
                id: 521, 
                username: 'elliot_the_wise', 
                questionIds: [4]
            }
        }, 
        questions: {
            1: {
                id: 1, 
                title: 'Is it normal to feel sore in my calves when I run?',
                body: 'It has been happening pretty recently over the past week or so.', 
                authorId: 599  
            }, 
            2: {
                id: 2, 
                title: 'I need help understanding what the this key word means.', 
                body: "The 'this' keyword is so confusing? Does this have something to do with closures?", 
                authorId: 44
            }, 
            3: {
                id: 3, 
                title: 'How do I stop node modules from being git committed?', 
                body: "I need help uderstanding how people don't commit their node modules on github? Something about a .gitignore file?", 
                authorId: 44 
            }, 
            4: {
                id: 4, 
                title: 'Does anyone know a great sushi place nearby?', 
                body: 'Need recommendations, help!', 
                authorId: 521
            }
        }, 
        answers: {
            1: {
                id: 1, 
                body: 'It is normal Phil! Just keep running, and it will be fine.', 
                authorId: 44
            }, 
            2: {
                id: 2, 
                body: 'This is refering to the context of the argument.', 
                authorId: 521
            }, 
            3: {
                id: 3, 
                body: 'I know some good sushi restaurants! Hit me up', 
                authorId: 44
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
    session: { currentUserId: 373}
}
```