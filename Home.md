# Process Centric Service 1 (main):

This is the first centric service for MyHealthyLife application. As for the centric 2 this service has to integrate all the data coming from the 4 primitive services. It performs requests for retrieving persons (and editing their data), the suggested foods, the goals for a user, the available measure types. The service also offers the possibility to register new users and get suggested sentences based on the measures of a particular user. These are all functions that provide a 'personal' interface for the end user, in the sense that the handled content regards always the single user. It runs as a RESTful service and as so it uses GET, POST, PUT, DELETE methods following the REST directives.

The main path that forms all the requests described in this document refer at the following link: [https://centric01-main.herokuapp.com/](https://centric01-main.herokuapp.com/).

## API documentation:

The requests provided by the centric 2 service are divided in the following main handlers:
- DataHandler
- FoodHandler
- DataHandler
- GoalHandler
- ListMeasureTypes
- PeopleHandler
- RegistrationHandler
- SentencesHandler
- UserMeasuresHandler

### DataHandler (/user/data path)

- GET /users/data/{username}:
Returns the Person object related to that username provided as input by the caller.

*Input parameters*:
- **username**: The username related to the person that wants to retrieve the data.

***

- GET /users/data/telegram/{username}:
Returns the Person object related to that telegram username provided as input by the caller.

*Input parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.

***

- GET /users/data/telegram/id/{telegramId}:
Returns the Person object related to that telegram ID provided as input by the caller.

*Input parameters*:
- **telegramId**: The telegram identifier related to the person that wants to retrieve the data.

***

- PUT /users/data/{username}:
Updates the data of a Person object. It will eventually return the same updated object if the process ends correctly.

*Input parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.
- **Person object**: The Person object with the updated values. For more details about the Person object check service01.

***

- DELETE /users/data:
Deletes a Person from the database. All the related data will be deleted as well.

*Input parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.

***


### FoodHandler (/foods path)

- GET /foods/{username}:
Returns the suggested foods for that particular user identified by its username. The suggested foods are calculated by the system by analysing all the measures contained in the measure history of a person. E.g. if the user gains weight and is already fat, the system will suggest foods with lower amount of calories.

*Input parameters*:
- **username**: The username related to the person that wants to retrieve the suggested foods.

***


### GoalHandler (/user/goals path)

- GET /user/goals/{username}:
Returns the goals for all measures to that particular user identified by its username. The username is sent as input by the caller.

*Input parameters*:
- **username**: The username related to the person that wants to retrieve his/her goals for all the measures available in the system.

***


### ListMeasureTypesHandler (/measuretypes path)

- GET /:
Returns all the measures available in the system. The measures are returned as a list of strings.

*Input parameters*:
No input parameter is required.

***


### PeopleHandler (/people path)

- GET /:
Returns all the people present in the database of service01. The list of people is returned in a PeopleList.

*Input parameters*:
No input parameter is required.

***


### RegistrationHandler (/user/register path)

- POST /:
Registers a new user in the system. The caller must provide the Person object containing the data of the new user that wants to register into the system.

*Input parameters*:
- **Person object**: The Person object containing the data of the new user that wants to register into the system.

***


### SentencesHandler (/sentence path)

- GET /sentence/random:
Returns a random sentence to the caller. The returned object is a Sentence object coming from service02 and its retrievement is totally random.

*Input parameters*:
No input parameter is required

***

- GET /sentence/{username}:
Returns a suggested sentence for that particular user identified by its username. The suggested sentence is calculated by the system by analysing all the measures contained in the measure history of a person. E.g. if the user has few steps and should improve with training, the system will suggest a specific sentence to motivate the user go out and run.

*Input parameters*:
- **username**: The username related to the person that wants to retrieve the suggested sentence.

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
