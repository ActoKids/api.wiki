For AWS API setup see this [link](https://github.com/ActoKids/api/wiki/AWS-Setup).

# POST event object to DynamoDB
GET example curl:
> curl -v -X GET https://api.enshaedn.com/v1/events

POST example curl:
> curl -H "Content-Type:application/json" -X POST -d '{"event_id":20,"user_name":"Enshaedn","event_name":"Class Demo","activity_type":"Art","description":"Class demo of POST method to DynamoDB","org_name":"NSC","location_name":"North Seattle College","location_address":"1280 Harrison St, Seattle, WA 98109","contact_name":"Alex","contact_phone":"206-579-6806","contact_email":"alexclontz@enshaedn.com","start_date_time":"2019-02-06 18:00","end_date_time":"2019-02-06 20:45","frequency":"Weekly","cost":"Time","picture_url":"none","min_age":20,"max_age":50,"disability_types":["Mobility"],"event_status":"Declined","approver":"Toddy","created_timestamp":"2019-02-05 12:08"}' https://api.enshaedn.com/v1/events

## Important curl notes:
* Use GET curl first to show there is no event_id = 20 in DynamoDB yet. It does give a 200 response, but returns an empty body because it doesn't exist.
* POST curl **only** works on Mac/Linux. I couldn't get it to work in Windows CMD. 
* POST curl function will work multiple times, but it will actually turn into, essentially, a PUT method the second time unless the event_id is changed as event_id is the primary key in DynamoDB.
* GET curl will **only** work 1 time to display the new item posted in DynamoDB. Currently my GET functionality is pulling a specific event_id, and I don't have /v1/events/{eventId} setup yet.

### Things to consider moving forward:
* Swagger needs to be updated again and changes need to be made. Need a consensus on using event or events.
* DynamoDB can't auto-increment a field like a relational (i.e. MySQL) DB can. One suggested work around is using UUID, but again that requires changes to Swagger and the API Gateway model.
* API Gateway model needs updating in general. Swagger suggests formats/patterns for some parameters, but I couldn't get those working properly with API Gateway. 
* API response codes need work to match Swagger. Didn't have enough time to figure those out. 
* POST request works and responds with a 200 code, but I haven't been able to figure out how to get it to return the body.

Branch Code for API Gateway model and Lambda function: [link](https://github.com/ActoKids/api/tree/alex_feature/sprint2_POSTmethod)