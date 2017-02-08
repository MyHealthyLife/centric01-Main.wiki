# Process Centric Service 1 (main):

Description

Look at: [https://service02-sentencegenerator.herokuapp.com/ws/sentences](https://service02-sentencegenerator.herokuapp.com/ws/sentences?wsdl) for the WSDL document.

## API documentation:
- GET /users/data/{username}:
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

- GET /measures/{username}/history:
Gives the possibility to get all the history of the measures

*Input parameters*:
- **username**:

***

- GET /measures/{username}/{mid}:
Gives the possibility to get a specific measure of a specific person

*Input parameters*:
- **username**:
- **mid**:

***

- PUT /measures/{username}/{mid}:
Gives the possibility to update a specific measure of a specific person

*Input parameters*:
- **username**:
- **mid**:

*Body*:
- **Measure** object:

***

- POST /measures/{username}/{mid}:
Gives the possibility to create a specific measure of a specific person

*Input parameters*:
- **username**:
- **mid**:

*Body*:
- **Measure** object:

***

- DELETE /measures/{username}/{mid}:
Gives the possibility to delete a specific measure of a specific person

*Input parameters*:
- **username**:
- **mid**:

***

- GET /measurestypes:
Gives the possibility to get all the available measure types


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

- GET /sentences{username}:
Returns a specific sentence based on the history of the person

*Input parameters*:
- **username**:

***

- GET /foods/{username}:
Returns specific foods based on the history of the person

*Input parameters*:
- **username**:
