For AWS API setup see this [link](https://github.com/ActoKids/api/wiki/AWS-Setup).

**NOTE: To be able to see CloudWatch Logs if you don't have CloudWatch permissions**

1. Go to Lambda Management Console in the AD 440 AWS account
2. Select ak-api-zak-lambda Function from the list
3. Top right corner - make sure zakSprint3GETAllEvents test is selected
4. Run the test - Expand Execution Result pane
5. Review CloudWatch code logs from the Log Output section at the bottom.

GET all events (school AWS account):
`curl -v https://91i4hx5677.execute-api.us-east-2.amazonaws.com/Sprint3/v1/events`

Success logs:
![ak-api-zak-lambda_cloudwatchlogs](https://user-images.githubusercontent.com/22527777/53077021-f5d2ec80-34a5-11e9-823f-1a6baf30d580.PNG)

GET event by id (personal AWS account):
`curl -v https://8cex032b53.execute-api.us-west-2.amazonaws.com/sprint2_test/v1/events/1`

Success logs:
![geteventsbyid_cloudwatch_success_log](https://user-images.githubusercontent.com/22527777/53074351-61fe2200-349f-11e9-8d2d-c9f5cf0892bf.PNG)
Log relevant information to CloudWatch for GET functions.

* log start and end of lambda function
* log event_id parameter for GET event by id call
* log in try catch for error, success and event not found
* console.error() for errors
* console.log() for non-errors

Branch Code for Lamda functions: [link]()
