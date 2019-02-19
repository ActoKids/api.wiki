Log relevant information to CloudWatch for DELETE.  Here is how we are implementing logging:

- log start and end of lambda
- log eventID parameter from DELETE call
- log in try catch for error and success
- console.error() for errors
- console.log() for non-errors

Time estimated: 4 hours
Actual Time: 2 hours

These can not be viewed on CloudWatch as of now because of **permission problems** with out school AWS account.

Here is the [branch](https://github.com/ActoKids/api/blob/travis_feature/sprint3/travis-sprint3/events/index.js) to view logging implementation

