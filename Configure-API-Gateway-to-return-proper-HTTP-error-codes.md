**Note**:  This wiki assumes an existing API Gateway with at least one resource, one method, and integration with a Lambda function written in Node.js version 8.1 or higher.  See part 1 of this [wiki](https://github.com/ActoKids/api/wiki/Creating-an-endpoint-to-support-filtering-data-based-on-query-string-parameters) for more info.

# Part 1: Add a Method Response
* From the API Gateway console, select the appropriate API from the list of available APIs.
* From the list of available Resources, click to to select a Method (e.g. GET) from beneath one of the Resources (e.g /events).
* From the Method Execution Diagram on the right, click 'Method Response'.
   * Click 'Add Response'
   * Enter the number for the desired HTTP status code (e.g. 500 for a generic server error) and click the check mark button to confirm. Add additional status codes in the same manner, as needed. 

# Part 2: Configure Lambda function
* From the Lambda console, select the function that will be triggered by a given API Gateway Resource and Method (e.g the function triggered by a GET request on /events)
* In the Function code editor, find the code block that handles errors of the type defined in the Method Response.  For example, an error related to connecting to or retrieving data from DynamoDB should ultimately result in an HTTP status code of 500.
* Use the static method, JSON.stringify() to parse the error object into a string before it is returned.
  * If you are returning an error response directly, the code would look like `return JSON.stringify(error)`
  * If you are using the handler's callback parameter, the code would look like `callback(JSON.stringify(error), null)`

# Part 3: Add an Integration Response
* Return to the Method Execution Diagram by clicking the Method name beneath the list of Resources.
* Click 'Integration Response'
* Click 'Add integration response'








