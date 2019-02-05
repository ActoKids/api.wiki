For AWS API setup see this [link](https://github.com/ActoKids/api/wiki/AWS-Setup).

# POST event object to DynamoDB

POST example curl:
> curl -H "Content-Type:application/json" -X POST -d '{"event_id":20,"user_name":"Enshaedn","event_name":"Class Demo","activity_type":"Art","description":"Class demo of POST method to DynamoDB","org_name":"NSC","location_name":"North Seattle College","location_address":"1280 Harrison St, Seattle, WA 98109","contact_name":"Alex","contact_phone":"206-579-6806","contact_email":"alexclontz@enshaedn.com","start_date_time":"2019-02-06 18:00","end_date_time":"2019-02-06 20:45","frequency":"Weekly","cost":"Time","picture_url":"none","min_age":20,"max_age":50,"disability_types":["Mobility"],"event_status":"Declined","approver":"Toddy","created_timestamp":"2019-02-05 12:08"}' https://api.enshaedn.com/v1/events

## Important curl notes
*This curl **only** works on Mac/Linux. I couldn't get it to work in Windows CMD. 
*This curl function will work multiple times, but it will actually turn into a PUT method the second time unless the event_id is changed.