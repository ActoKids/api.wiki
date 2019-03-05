Note: This wiki assumes an existing API and an existing Lambda function, set up with an API trigger. 

# Create Resource in API Gateway
* From the API Gateway console, select the appropriate API from the list of available APIs
* Click to highlight a resource (e.g. '/events'), click the 'Actions' button, and select 'Create Resource'.
  * Enter a name for the resource (e.g  'eventsFilter').  This will also be the Resource Path name.
  * Check the box beside 'Enable API Gateway CORS'.
  * Leave the box beside 'Configure as proxy resource' unchecked.
  * Click 'Create Resource'.  Note: resource creation may take a few minutes.
* 
