For AWS API setup see this [link](https://github.com/ActoKids/api/wiki/AWS-Setup).

# POST event object to DynamoDB
GET example curl:
> curl -v -X GET https://le0bmpbz41.execute-api.us-east-2.amazonaws.com/1box/events

POST example curl:
> curl -H "Content-Type:application/json" -X POST -d '{"event_id":"temp","user_name":"Enshaedn","event_name":"Class Demo","event_link":"actokids.org","activity_type":"Art","description":"Demo of POST method to DynamoDB - updated.","org_name":"NSC","location_name":"North Seattle College","location_address":"1280 Harrison St, Seattle, WA 98109","contact_name":"Alex","contact_phone":"206-579-6806","contact_email":"alexclontz@enshaedn.com","start_date_time":"2019-02-13T18:00:00.000Z","end_date_time":"2019-02-13T20:45:00.000Z","frequency":"Weekly","cost":0.00,"picture_url":"none","min_age":20,"max_age":50,"disability_types":["Mobility"],"event_status":"Declined","approver":"Toddy","created_timestamp":"2019-02-10T14:43:00.000Z"}' https://le0bmpbz41.execute-api.us-east-2.amazonaws.com/1box/events

## Important curl notes:
* POST curl **only** works on Mac/Linux. I couldn't get it to work in Windows CMD. 
* POST curl function will work multiple times and return the new event_id each time.
* GET curl shows that an event has previously been posted to DynamoDB.
* Currently my GET functionality is pulling a specific event_id, and I don't have /v1/events/{eventId} setup yet.

### Things to consider moving forward:
* DynamoDB can't auto-increment a field like a relational (i.e. MySQL) DB can. Switched to UUID for the time being.
* API Gateway model needs more updating. Swagger suggests formats/patterns for some parameters, but I couldn't get all of them working properly with API Gateway. 
* OpenAPI 3.0 says nullable: true is a valid parameter field, but I couldn't get it to work in Swagger or API Gateway. Wanted to use it for the picture_url so that null could be passed instead of "none" since "" gets rejected in API Gateway.
* API response codes need work to match Swagger. Didn't have enough time to figure those out. 

### Sprint 2 - Branch Code for API Gateway model and Lambda function: [link](https://github.com/ActoKids/api/tree/alex_feature/sprint2_POSTmethod)
### Updated - Branch Code for API Gateway model and Lambda function: [link](https://github.com/ActoKids/api/tree/alex_feature/event_model_update)