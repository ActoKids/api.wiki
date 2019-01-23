Test for DocumentDB and Lambda:

To start the cost for testing was already about 60$ (40$ from Zak's repo and 20$ from mine), so using DocumentDB is a no go. On-Demand Instances let you pay by the hour so the cost was mostly for the time on (see billing details below). For this demo I opened a DocumentDB cluster, EC2 instance, and two Lambda functions. With the EC2 instance I was able to read and write to the database using SSH however with the Lambda functions I kept receiving 500 response (internal server error). A major problem is how new DocuementDB is and this results in a lack of documentation and online resources. The only way to get help is to open a support ticket but this seems pointless at the price of using the service for only one day being 40$. My recommendation is to run from DocumentDB and never use it. Using a regular EC2 with MongoDB would be much cheaper.  Time spent was about 8 hours.  Here is the repo to see the code -> https://github.com/T-travis/DocumentDB-Demo

For the demo I used this website, https://hackernoon.com/building-a-serverless-rest-api-with-node-js-and-mongodb-2e0ed0638f47, as a start but only used what was needed.

BILLING DETAILS FOR MY ACCOUNT (not including Zak's)
Amazon DocumentDB (with MongoDB compatibility) $20.55
$0.021 per additional GB-month of backup storage exceeding free allocation for Amazon DocumentDB0.000002 GB-Mo$0.00
$0.10 per GB-month of consumed storage (Amazon DocumentDB)0.000002 GB-Mo$0.00
$0.20 per 1 million I/O requests (Amazon DocumentDB)247,553 IOs$0.05
$0.277 per db.r4.large instance hour (or partial hour) running Amazon DocumentDB74 Hrs$20.50
Total = $20.55


Test for DynamoDB and Lambda:

Because this mostly seemed a waste of helping the team I also implemented a demo with DynamoDB and Lambda and helped my group get a demo working.  One problem we had was CORS, I found a way for the demo to work but we could use an explanation or lecture of how to set this up correctly.  Here is the repo to see the code -> https://github.com/T-travis/Lambda-DynamoDB-Demo
