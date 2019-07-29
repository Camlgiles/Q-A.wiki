entities: {

questions: {  

  1. {
     id: 1,
     body: "school or bootcamp?",
     authorId: 3,
   },
  2: {
    id: 2,
    body: "best computer porgramming joke?",
    authorId: 2,
  },
  3: {
    id: 3,
    body: "whats the easiest programming language?",
    authorId: 7,
  }
},
users: {
  11: {
    id: 11,
    username: "cameron",
    authoredQuestions: [1, 14], 
    authoredAnswers: [2]
  },
  25: {
    id: 25,
    username: "elon",
    authoredQuestions: [2],
    authoredAnswers: [15, 16, 22, 44]
  }
},
answers: {
  10: {
    userId: 11,
    questionId: 1,
  },
  11: {
    userId: 25,
    questionId: 2,
  },
  12: {
    userId: 25,
    questionId: 3,
  },
}
}

errors: {

login: ["Incorrect username/password combination"],
QuestionForm: ["Question body cannot be blank"],
AnswerForm: ['Answer body cannot be blank']
},

session: { currentUserId: 25 } }