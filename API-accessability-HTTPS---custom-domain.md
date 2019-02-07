1. Register a domain name using the registrar of your choice.

2. Create a Hosted Zone in AWS Route 53 -- note the nameservers (NS) values provided.
![](https://i.imgur.com/pL1kN98.jpg)
3. If the domain was registered using something other than AWS Route 53 (e.g. Google Domains), use the management tools of the third-party registrar to configure custom nameservers.  
4. Replace the default values with those provided by AWS.
https://i.imgur.com/XGGPRHX.jpg
5. Use AWS Certificate Manager to request a certificate.  NOTE: for an Edge-optimized API you must request a certificate from within the US East (N. Virginia region).  Certificate creation can take 30 minutes or more.
     * Click "Request Certificate".  
     * On the next page, select "Request a public certificate" and  click the "Request a certificate button"
     * On the "Add domain names" page, enter the domain name for the api -- e.g. api.example.com
     * On the "Select Validation Method" page, select "DNS validation" and click "Review".
     * If all looks good, select "Confirm and Request"
     * On the next page, the validation status for your domain will be "Pending validation".  Click the black arrow beside 
       your domain name and click, "Create record in Route 53".  A modal will appear.  Click "Create".
     * Click "Continue".  That status will say "Pending validation" for up to 30 minutes.  You may need to refresh the page to see the updated status.
6. Once you have  a valid certificate, return to the region where your API is hosted and open the API Gateway console.  
     * Select "Custom Domain Names" from the menu on the left
     * Click "Create Custom Domain Name"
     * Select "HTTP", enter your domain name (e.g. api.example.com), select "Edge optimized", select your newly-created 
     certificate from the dropdown, and click "Save".




6. 


