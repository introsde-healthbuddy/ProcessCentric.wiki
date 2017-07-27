Heroku Link

https://healthbuddy-processcentric.herokuapp.com/

REST Web Service

// PERSON

GET /person/{personId} : This request uses XML and returns the details of the user along with his health profile information.

PUT /person/{personId} : This request uses XML and updates the details of the user along with his health profile information.

POST /person/{personId} : This requests uses XML and saves the details of the user along with his health profile information.

DELETE /person/{personId} : This requests uses XML and deletes the details of the user along with his health profile.

// ACTIVITIES

GET /activities/{personId} : This requests uses XML and gets the activities of the user.

PUT /activities/{personId} : This requests uses XML and updates the activities of the user.

POST /activities/{personId} : This requests uses XML and creates activities for the user.

DELETE /activities/{personId} : This requests uses XML and deletes activities of the user.

// GOALS

GET /goals/{personId} : This requests uses XML and gets the goals of the user.

PUT /goals/{personId} : This requests uses XML and gets the goals of the user.

POST /goals/{personId} : This requests uses XML and gets the goals of the user.

DELETE /goals/{personId} : This requests uses XML and deletes the goals of the user.

// HEALTHMEASURE

GET /measure/history/{personId}/{mtype} : This request gets the health history of a person by type of measure (height, weight, etc.)

PUT /measure/{personId} : This request updates a health measure of person.

POST /measure/{personId} : This requests creates a health measure of a person.

// FOOD

GET /food/search/{food description} : get Food suggestions from external API by using food description

// EXERCISES

GET /exercises : get list of exercises to perform