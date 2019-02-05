DELETE Event item from DynamoDB:

DELETE Example (THIS DEMO ONLY WORKS ONCE!):
curl -v -H "Content-Type:application/json" -X DELETE https://utm0eolzl6.execute-api.us-west-2.amazonaws.com/v1/events/{eventID} -d '{"id":"1", "approved": "approved"}'

To view the code for the function got to this [branch](https://github.com/ActoKids/api/tree/travis_feature/sprint2-delete-lambda-dynamodb/sprint-2-dynamodb-deleteItem).

**Things to consider moving forward:**
* The "id" is the Primary Key and the "approved" is the Sort Key.  This brings up the question for what we will ultimately use for the Sort Key to help retrieving of Events. 

* Deleting works and returns a status code 200 along with the deleted output for the user.  These brings up the question, what to return to the client upon success? 

* For failure there are three responses in the Swagger file I have failed to implement as of yet.  These are 400 for an invalid id, 404 for an event not found, and 500 for db connection problems. As of now I can get a 400 response but it goes to the response body so I need to find a way to map error status codes to the response header as a later task in the next sprint. 

