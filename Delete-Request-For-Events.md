DELETE Event item from DynamoDB:

DELETE Example:
curl -v -H "Content-Type:application/json" -X DELETE https://wkyrrytkac.execute-api.us-west-2.amazonaws.com/v1/event/{eventID} -d '{"id":"1", "approved": "pending"}'

**Things to consider:**
* The "id" is the Primary Key and the "approved" is the Sort Key.  This brings up the question for what we will ultimately use for the Sort Key to help retrieving of Events. 

* Deleting works and returns a status code 200 along with the deleted output for the user.  These brings up the question, what to return to the client upon success? 

* For failure there are three responses in the Swagger file I have failed to implement as of yet.  These are 400 for an invalid id, 404 for an event not found, and 500 for db connection problems.  

* Last, /v1/event/{eventID} is for DELETE, GET, and PUT.  So I need to find the proper way to test for each type of call. 