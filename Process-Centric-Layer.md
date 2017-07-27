Heroku Link

https://healthbuddy-processcentric.herokuapp.com/

REST Web Service

// PERSON

GET /person/{personId} : This request uses XML and returns the details of the user along with his health profile information.

PUT /person/{personId} : This request uses XML and updates the details of the user along with his health profile information.

POST /person{personId} : This requests uses XML and saves the details of the user along with his health profile information.

// ACTIVITIES

GET /activities/{personId} : This requests uses JSON and gets the activities of the user.

PUT /activities/{personId} :

POST /activities/{personId} :

// GOALS

GET /goals/{personId} : 

PUT /goals/{personId} :

POST /goals/{personId} :

// HEALTHMEASURE

GET /measure/history/{personId}/{mid}

PUT /measure/{personId}

POST /measure/{personId}

// FOOD

GET /food/search/{food description}

// EXERCISES

GET /exercises