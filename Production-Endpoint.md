Configure API Gateway with domains and SSL for all endpoints for the Production environment. 

**STEPS TO CONFIGURE PROD ENDPOINT:**
- Teammate from the DevOps for this task: Lyndon Pereira
- Steps Summarized from Jon's [wiki](https://github.com/ActoKids/api/wiki/API-accessability-via-HTTPS-custom-domain) to create a custom domain for API Gateway API.  Very good wiki as well.
- Hosted Zone in AWS Route 53 was already created.
- I used AWS Certificate Manager to request a certificate.
- I added the custom domain to API Gateway, used regional API deployment option.
- I created a test Lambda in production region, Oregon, to show it is working as you can test below.
- Lyndon gave me permissions for all of these: Cert. Manager, API Gateway, Lambda so I could complete this sprint.  See bug links below for more info on this.  In short this was because production is in Oregon and the api-team has been in Ohio so I lacked needed permissions for this sprint.
- **Prod Endpoint DEMO** ->   [https://api.2edusite.com/v1/events](https://api.2edusite.com/v1/events) 
- The demo may not work after the sprint if the resources are cleaned up.
- One thing to note, the endpoint only works with https and not http


Bug created in devops repo https://github.com/ActoKids/devops/issues/34

Bug created in devops repo https://github.com/ActoKids/devops/issues/35
