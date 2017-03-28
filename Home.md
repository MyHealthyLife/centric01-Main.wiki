# Process Centric Service 1 (main):

This is the first centric service for MyHealthyLife application. As for the centric 2 this service has to integrate all the data coming from the 4 primitive services. It performs requests for retrieving persons (and editing their data), the suggested foods, the goals for a user, the available measure types. The service also offers the possibility to register new users and get suggested sentences based on the measures of a particular user. These are all functions that provide a 'personal' interface for the end user, in the sense that the handled content regards always the single user. It runs as a RESTful service and as so it uses GET, POST, PUT, DELETE methods following the REST directives.

The main path that forms all the requests described in this document refer at the following link: [https://centric02-social.herokuapp.com/](https://centric01-main.herokuapp.com/).

## API documentation:

The requests provided by the centric 2 service are divided in the following main handlers:
- FoodHandler
- DataHandler
- GoalHandler
- ListMeasureTypes
- PeopleHandler
- RegistrationHandler
- SentencesHandler
- UserMeasuresHandler

### GoalHandler (/goals path)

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
