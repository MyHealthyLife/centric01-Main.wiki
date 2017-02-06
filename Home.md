# Process Centric Service 1 (main):

Description

Look at: [https://service02-sentencegenerator.herokuapp.com/ws/sentences](https://service02-sentencegenerator.herokuapp.com/ws/sentences?wsdl) for the WSDL document.

## API documentation:
- GET /users/data:
Returns a Person object.

*Input parameters*:
- **username**:

***

- PUT /users/data:
Gives the possibility to change the user data

*Input parameters*:
- **Person**:

***

- DELETE /users/data:
Gives the possibility to delete a user

*Input parameters*:
- **username**:

***

- GET /users/goal:
Returns the Goal object containing the current value and the optimal value the user needs to reach.

*Input parameters*:
- **username**:

***

- POST /users/register:
Gives the possibility to register new users

*Input parameters*:
- **username**:

***

- GET /sentences/random:
Returns a random sentence

***

- GET /sentences:
Returns a specific sentence based on the history of the person

*Input parameters*:
- **username**:

***

- GET /sentences:
Returns a specific sentence based on the history of the person

*Input parameters*:
- **username**:
