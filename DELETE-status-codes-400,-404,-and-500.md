**DELETE Status Codes:**

- I was able to get the api call to return 404 for event not found, 400 for invalid input parameter, and 500 for Internal Server Error.  To get this to work I had to enable "Use Lambda Proxy integration" in the api gateway so this should be looked more.

- To handle the 400 response for invalid input I used the npm package [uuid-validate](https://www.npmjs.com/package/uuid-validate).

- Last, I have a working example with curl but not with a browser.  If we need to enable cors I will have to find out why this isn't working even though it is enabled.

**CURL DEMO:**

- This call results in a 200 response and deletes the item (TEST ONLY ONCE):
`curl -v -H "Content-Type:application/json" -X DELETE https://utm0eolzl6.execute-api.us-west-2.amazonaws.com/v1/events/45745c60-7b1a-11e8-9c9c-2d42b21b1a3e`

- This call results in a 404 response for an item not found:
`curl -v -H "Content-Type:application/json" -X DELETE https://utm0eolzl6.execute-api.us-west-2.amazonaws.com/v1/events/19804fb0-2ef7-11e9-9410-6fc947de620e`

- This call results in a 400 response for invalid input (not uuid version 1):
`curl -v -H "Content-Type:application/json" -X DELETE https://utm0eolzl6.execute-api.us-west-2.amazonaws.com/v1/events/1`

This Github [branch](https://github.com/ActoKids/api/tree/travis_feature/sprint3/sprint3/events) is only a copy of the index.js file stored in AWS for Toddy's viewing.