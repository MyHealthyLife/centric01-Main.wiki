# Process Centric Service 1 (main):

This is the first centric service for MyHealthyLife application. As for the centric 2 this service has to integrate all the data coming from the 4 primitive services. It performs requests for retrieving persons (and editing their data), the suggested foods, the goals for a user, the available measure types. The service also offers the possibility to register new users and get suggested sentences based on the measures of a particular user. These are all functions that provide a 'personal' interface for the end user, in the sense that the handled content regards always the single user. It runs as a RESTful service and as so it uses GET, POST, PUT, DELETE methods following the REST directives.

The main path that forms all the requests described in this document refer at the following link: [https://centric01-main.herokuapp.com/](https://centric01-main.herokuapp.com/).

The WADL file can be found at the following link: [https://centric01-main.herokuapp.com/application.wadl](https://centric01-main.herokuapp.com/application.wadl "")

## API documentation:

The requests provided by the centric 2 service are divided in the following main handlers:
- DataHandler
- FoodHandler
- GoalHandler
- ListMeasureTypes
- PeopleHandler
- RegistrationHandler
- SentencesHandler
- UserMeasuresHandler
- WeatherForecast

### DataHandler (/user/data path)

- GET /users/data/{username}:
Returns the [Person](#person "") object related to that username provided as input by the caller.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve the data.

***

- GET /users/data/telegram/{username}:
Returns the [Person](#person "") object related to that telegram username provided as input by the caller.

*Path parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.

***

- GET /users/data/telegram/id/{telegramId}:
Returns the [Person](#person "") object related to that telegram ID provided as input by the caller.

*Path parameters*:
- **telegramId**: The telegram identifier related to the person that wants to retrieve the data.

***

- PUT /users/data/{username}:
Updates the data of a [Person](#person "") object. It will eventually return the same updated object if the process ends correctly.

*Path parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.

*Body of the request:*
- **Person object**: The [Person](#person "") object with the updated values.

***

- DELETE /users/data/{username}:
Deletes a Person from the database. All the related data will be deleted as well.

*Path parameters*:
- **username**: The telegram username related to the person that wants to retrieve the data.

***


### FoodHandler (/foods path)

- GET /foods/{username}:
Returns the suggested foods for that particular user identified by its username. The suggested foods are calculated by the system by analysing all the measures contained in the measure history of a person. E.g. if the user gains weight and is already fat, the system will suggest foods with lower amount of calories.

This request return a [Foods](#foods "") object which contains a list of [Food](#food "") objects.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve the suggested foods.

***


### GoalHandler (/user/goals path)

- GET /user/goals/{username}:
Returns the [goals](#goals "") for all measures to that particular user identified by its username. The username is sent as input by the caller.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve his/her goals for all the measures available in the system.

***


### ListMeasureTypesHandler (/measuretypes path)

- GET /measuretypes:
Returns all the measures types available in the system (height, weight, etc..).

*Input parameters*:
No input parameter is required.

The result of this request contains a list of [measureType](#measure_type "") object which contains only a string with the name of the category.

***


### PeopleHandler (/people path)

- GET /people:
Returns all the people present in the database of service01. The list of people is returned in a [PeopleList](#people "").

*Input parameters*:
No input parameter is required.

***


### RegistrationHandler (/user/register path)

- POST /user/register:
Registers a new user in the system. The caller must provide the Person object containing the data of the new user that wants to register into the system.

*Body of the request*:
- **Person object**: The [Person](#person "") object containing the data of the new user that wants to register into the system.

***


### SentencesHandler (/sentence path)

- GET /sentence/random:
Returns a random sentence to the caller. The returned object is a [Sentence](#sentence "") object coming from service02 and its retrievement is totally random.

*Input parameters*:
No input parameter is required

***

- GET /sentence/{username}:
Returns a suggested [sentence](#sentence "") for that particular user identified by its username. The suggested sentence is calculated by the system by analysing all the measures contained in the measure history of a person. E.g. if the user has few steps and should improve with training, the system will suggest a specific sentence to motivate the user go out and run.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve the suggested sentence.

***

- GET /sentence/weather/{username}:
Returns a suggested [sentence](#sentence "") for that particular user based on the current local weather. The suggested sentence is calculated by the system by analysing the results coming from the external adapter (the one from openweather) and retrieving a possible sentence that tells the user how to train in all different weather configurations. E.g. if the local weather says it's raining, then the system will tell the user to do some indoor training/activity. The suggested sentence is returned as a custom object containing the two parts of the sentence (the one related to the weather and the one that tells the user what to do) and some useful weather information.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve the suggested sentence based on the local weather information.

***


### UserMeasuresHandler (/measure path)

- GET /measure/{username}/history:
Returns the measure history of a specific person identified by its username. The measure history contains all the measures registered in the system for that particular user.

This request return a [MeasureHistory](#measure_history "") object.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve his/her entire measure history

***

- GET /measure/{username}/{mid}:
Returns a specific [measure](#measure "") (identified by its measure id) of a specific person identified by its username. The object returned is a Measure object and contains all the information regarding that particular measure (such as measure id, measure value, type...)

*Path parameters*:
- **username**: The username related to the person that wants to retrieve one of his/her measures
- **mid**: The identifier of the measure the user wants to retrieve

***

- PUT /measures/{username}/{mid}:
Updates a specific [measure](#measure "") (identified by its measure id) of a specific person identified by its username. The caller must provide the Measure object with the updated values. The object returned is the updated Measure object.

*Path parameters*:
- **username**: The username related to the person that wants to retrieve one of his/her measures
- **mid**: The identifier of the measure the user wants to update

*Body of the request*:
- **Measure object**: The [Measure](#measure "") object containing the updated values for that measure.

***

- POST /measures/{username}/{mid}:
Creates a measure for a specific person identified by its username. The caller must provide the Measure object that wants to create. The object returned is the created Measure object.

*Path parameters*:
- **username**: The username related to the person that wants to create a measures
- **mid**: The identifier of the measure the user wants to create

*Body of the request*:
- **Measure object**: The [Measure](#measure "") object containing the measure the user wants to create.

***

- DELETE /measures/{username}/{mid}:
Deletes a specific [measure](#measure "") for a specific person identified by its username. The caller must provide the identifier of the Measure object that wants to delete. The object returned is a single Integer object containing the measure identifier of the deleted measure.

*Path parameters*:
- **username**: The username related to the person that wants to delete a measures
- **mid**: The identifier of the measure the user wants to delete

***

# WeatherForecast (/weather)

- GET /weather/{username}:

This method return the weather forecast for the area into a specific person live.

This method returns a [Current](#current "") object which contains the weather information.

*Path parameters*:
- **username**: The username of the person who want to get the weather forecast.

***


# Backup requests (to check)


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

# Objects description:

- <a name="person"></a>**Person**

This object contains all the personal information of the person. It contains:

- the id of the person;
- the name of the person;
- the surname;
- the birthrate;
- the username;
- the password;
- the city into the person live;
- the country into the person live;
- the username of the telegram account of the person;
- the ID of the telegram account of the person
- A boolean value which specify if the telegram account of the person is visible.
- the current health state of the person.

The *Person* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">

    <xs:element name="person" type="tns:person"/>

    <xs:complexType name="person">
        <xs:sequence>
            <xs:element name="birthdate" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="city" type="xs:string" minOccurs="0"/>
            <xs:element name="country" type="xs:string" minOccurs="0"/>
            <xs:element name="firstname" type="xs:string" minOccurs="0"/>
            <xs:element name="healthProfile" type="tns:healthProfile_type" minOccurs="0"/>
            <xs:element name="idPerson" type="xs:long"/>
            <xs:element name="lastname" type="xs:string" minOccurs="0"/>
            <xs:element name="password" type="xs:string" minOccurs="0"/>
            <xs:element name="sex" type="xs:string" minOccurs="0"/>
            <xs:element name="telegramID" type="xs:string" minOccurs="0"/>
            <xs:element name="telegramUsername" type="xs:string" minOccurs="0"/>
            <xs:element name="username" type="xs:string" minOccurs="0"/>
            <xs:element name="usernameVisible" type="xs:boolean" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="healthProfile_type">
        <xs:sequence>
            <xs:element name="currentHealth" type="tns:currentHealth_type" minOccurs="0"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="currentHealth_type">
        <xs:sequence>
            <xs:element name="measure" type="tns:measure_type" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="measure_type">
        <xs:sequence>
            <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
            <xs:element name="measureType" type="xs:string" minOccurs="0"/>
            <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
            <xs:element name="mid" type="xs:long"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>
```

***
- <a name="people"></a> **PeopleList**

This object contain a list of [Person](#person "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">

  <xs:element name="people" type="tns:people"/>

  <xs:complexType name="people">
    <xs:sequence>
      <xs:element name="person" type="tns:person" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="person">
    <xs:sequence>
      <xs:element name="birthdate" type="xs:dateTime" minOccurs="0"/>
      <xs:element name="city" type="xs:string" minOccurs="0"/>
      <xs:element name="country" type="xs:string" minOccurs="0"/>
      <xs:element name="firstname" type="xs:string" minOccurs="0"/>
      <xs:element name="healthProfile" type="tns:healthProfile" minOccurs="0"/>
      <xs:element name="idPerson" type="xs:long"/>
      <xs:element name="lastname" type="xs:string" minOccurs="0"/>
      <xs:element name="password" type="xs:string" minOccurs="0"/>
      <xs:element name="sex" type="xs:string" minOccurs="0"/>
      <xs:element name="telegramID" type="xs:string" minOccurs="0"/>
      <xs:element name="telegramUsername" type="xs:string" minOccurs="0"/>
      <xs:element name="username" type="xs:string" minOccurs="0"/>
      <xs:element name="usernameVisible" type="xs:boolean" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="healthProfile">
    <xs:sequence>
      <xs:element name="currentHealth" type="tns:currentHealth" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="currentHealth">
    <xs:sequence>
      <xs:element name="measure" type="tns:measure" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="measure">
    <xs:sequence>
      <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
      <xs:element name="measureType" type="xs:string" minOccurs="0"/>
      <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
      <xs:element name="mid" type="xs:long"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="measureHistory">
    <xs:sequence>
      <xs:element name="measures" type="tns:measure" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```
***

- <a name="foods"></a>**Foods**

This object contains a list of [Food](#food "") object and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">
  <xs:element name="food" type="tns:food"/>
  <xs:element name="foodType" type="tns:foodType"/>
  <xs:element name="foods" type="tns:foodList"/>
  <xs:complexType name="foodList">
    <xs:sequence>
      <xs:element name="food" type="tns:food" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="tns:foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```

***

- <a name="food"></a>**Food**

This object contains all the information about a specific food.
It contains:

- the id of the food;
- the name of the food;
- the amount of the calories of the food;
- the data about the category which the food belong to (fruit, vegetables, etc...).

The *Food* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">

  <xs:element name="food" type="tns:food"/>

  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="tns:foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="goals"></a> **Goals**

This object contain a list of [Goals](#goal "") object and it is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">
  <xs:element name="goal" type="goal"/>
  <xs:element name="goal_element" type="goalList"/>
  <xs:complexType name="goalList">
    <xs:sequence>
      <xs:element name="goals" type="goal" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="goal">
    <xs:sequence>
      <xs:element name="actualValue" type="xs:double" minOccurs="0"/>
      <xs:element name="difference" type="xs:double" minOccurs="0"/>
      <xs:element name="goalName" type="xs:string" minOccurs="0"/>
      <xs:element name="valueToReach" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```
***

- <a name="goal"></a> **Goal**

This object represent the goal of a person on a specific parameters. It contains the optimal value for a parameter for a person and the total to gain or less in order to obtain the optimal value.

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">
  <xs:element name="goal" type="goal"/>

  <xs:complexType name="goal">
    <xs:sequence>
      <xs:element name="actualValue" type="xs:double" minOccurs="0"/>
      <xs:element name="difference" type="xs:double" minOccurs="0"/>
      <xs:element name="goalName" type="xs:string" minOccurs="0"/>
      <xs:element name="valueToReach" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```

***

- <a name="measure_type"></a> **measure type list**

This object contains a list of *measureType* object which contains only a string with the name of the category.

These objects are defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">

  <xs:element name="measureTypes" type="tns:measureTypeList"/>
  <xs:complexType name="measureTypeList">
    <xs:sequence>
      <xs:element name="measureType" type="xs:string" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```

***

- <a name="sentence"></a> **Sentence**

This object represent a single sentence and contains:

- the id (identifier) of the sentence;
- the text of the sentence;
- the URL for the image related to that sentence;
- the [SentenceType](#sentence_type "") reference for the type related to the sentence;

The *Sentence* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.sentencegenerator.myhealthylife/">
  <xs:element name="sentence" type="tns:sentence"/>
  <xs:element name="sentenceType" type="tns:sentenceType"/>
  <xs:complexType name="sentence">
    <xs:sequence>
      <xs:element name="idSentence" type="xs:long" minOccurs="0"/>
      <xs:element name="text" type="xs:string" minOccurs="0"/>
      <xs:element name="url" type="xs:string" minOccurs="0"/>
      <xs:element name="sentenceType" type="tns:sentenceType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```

***

- <a name="sentence_type"></a> **SentenceType**

This object represents the type related to a sentence and contains:

- the id (identifier) of the type;
- the name of the type;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.sentencegenerator.myhealthylife/">

  <xs:element name="sentenceType" type="tns:sentenceType"/>
  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```
***

- <a name="measure_history"></a> **MeasureHistory**

This object contains a list of [Measure](#measure "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">

  <xs:element name="measure_hystory" type="tns:measureHistory"/>

  <xs:complexType name="measure">
    <xs:sequence>
      <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
      <xs:element name="measureType" type="xs:string" minOccurs="0"/>
      <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
      <xs:element name="mid" type="xs:long"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="measureHistory">
    <xs:sequence>
      <xs:element name="measures" type="tns:measure" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```
***

- <a name="measure"></a> **Measure**

This object represent a measure, it contains:

- the name of the measure;
- the type of the measure (e.g. steps, height, etc..);
- the value of the measure.


The Measure object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">

  <xs:element name="measure" type="tns:measure"/>

  <xs:complexType name="measure">
    <xs:sequence>
      <xs:element name="dateRegistered" type="xs:dateTime" minOccurs="0"/>
      <xs:element name="measureType" type="xs:string" minOccurs="0"/>
      <xs:element name="measureValue" type="xs:double" minOccurs="0"/>
      <xs:element name="mid" type="xs:long"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
```

***

- <a name="current"></a> **Current**

This object contain the weather condition of a specific area. It contains:

- location information;
- temperature information;
- humidity information;
- pressure information;
- wind information;
- clouds information;
- visibility information;
- precipitation information;
- weather information (sunny, cloudy, rainy, etc..)
- the date on which this information has been updated last time.


The *Current* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.dataservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.dataservice.myhealthylife/">
  <xs:element name="current" type="tns:current_type"/>
  <xs:complexType name="current_type">
    <xs:sequence>
      <xs:element name="city" type="tns:city_type"/>
      <xs:element name="temperature" type="tns:temperature_type"/>
      <xs:element name="humidity" type="tns:umidity_type"/>
      <xs:element name="pressure" type="tns:pressure_type"/>
      <xs:element name="wind" type="tns:wind_type"/>
      <xs:element name="clouds" type="tns:clouds_type"/>
      <xs:element name="visibility" type="tns:visibility_type"/>
      <xs:element name="precipitation" type="tns:precipitation_type"/>
      <xs:element name="weather" type="tns:weather_type"/>
      <xs:element name="lastupdate" type="tns:lastupdate_type"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="city_type">
    <xs:sequence>
      <xs:element name="coord" type="tns:coord_type"/>
      <xs:element name="country" type="xs:string"/>
      <xs:element name="sun" type="tns:sun_type"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:long"/>
    <xs:attribute name="name" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="coord_type">
    <xs:sequence/>
    <xs:attribute name="lon" type="xs:float"/>
    <xs:attribute name="lat" type="xs:float"/>
  </xs:complexType>
  <xs:complexType name="sun_type">
    <xs:sequence/>
    <xs:attribute name="rise" type="xs:dateTime"/>
    <xs:attribute name="set" type="xs:dateTime"/>
  </xs:complexType>
  <xs:complexType name="temperature_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="min" type="xs:float"/>
    <xs:attribute name="max" type="xs:float"/>
    <xs:attribute name="unit" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="umidity_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="unit" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="pressure_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="unit" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="wind_type">
    <xs:sequence>
      <xs:element name="speed" type="tns:speed_type"/>
      <xs:element name="gusts" type="xs:string"/>
      <xs:element name="direction" type="tns:direction_type"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="speed_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="name" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="direction_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="code" type="xs:string"/>
    <xs:attribute name="name" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="clouds_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
    <xs:attribute name="name" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="visibility_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:float"/>
  </xs:complexType>
  <xs:complexType name="precipitation_type">
    <xs:sequence/>
    <xs:attribute name="mode" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="weather_type">
    <xs:sequence/>
    <xs:attribute name="number" type="xs:float"/>
    <xs:attribute name="value" type="xs:string"/>
    <xs:attribute name="icon" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="lastupdate_type">
    <xs:sequence/>
    <xs:attribute name="value" type="xs:dateTime"/>
  </xs:complexType>
</xs:schema>

```