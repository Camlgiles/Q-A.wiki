## HTML  

GET / StaticPagesController#root  

# API Endpoints  

## users  

GET /api/users

POST /api/users - sign up  

## session  

POST /api/session - log in  

DELETE /api/session - log out  

## questions  

GET /api/questions - returns questions 

GET /api/questions/:id - returns specific question

POST /api/questions - creates a question 

PATCH /api/questions/:id - edit a question

DELETE /api/questions/:id - remove a question 

## comments

GET /api/questions/:id/comments - returns comments

GET /api/questions/:id/comments/:id - returns specific comment 

POST /questions/:id/comments - creates a comment  

PATCH /questions/:id/comments/:id - edit a comment 

DELETE /api/questions/:id/comments/:id - remove a comment