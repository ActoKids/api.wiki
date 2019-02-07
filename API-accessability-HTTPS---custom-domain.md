1. Register a domain name using the registrar of your choice
<blockquote class="imgur-embed-pub" lang="en" data-id="a/wcMnjea"><a href="//imgur.com/wcMnjea"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
2. Create a Hosted Zone in AWS Route 53 -- note the nameservers (NS) values provided.
3. If the domain was registered using something other than AWS Route 53 (e.g. Google Domains), use the management tools of the third-party registrar to configure custom nameservers.  
4. Replace the default values with those provided by AWS.
5. Use AWS Certificate Manager to request a certificate.  NOTE: for an Edge-optimized API you must request a certificate from within the US East (N. Virginia region).  Certificate creation can take 30 minutes or more.
6. Return to the region where your API is hosted and open the API Gateway console.  


