# Create user groups
![](https://i.imgur.com/ZpmkcOz.png)
# Create identity pool
![](https://i.imgur.com/ywRBTyS.png)
# Change role selection based on token of user
![](https://i.imgur.com/rPQ0Hjd.png)
# Create full access API permission for example Superadmin role
![](https://i.imgur.com/Z7ZUdTr.png)
# Create limited access API permission for example Standard Admin role
![](https://i.imgur.com/GvEXwia.png)
# Create role to attach API Full Access permission
![](https://i.imgur.com/5PDKOsT.png)
# Add role to Cognito User Pool Superadmin Group
![](https://i.imgur.com/7fwU0SW.png)
# Change API Authorization to AWS_IAM
![](https://i.imgur.com/H863VV1.png)
# Get Cognito Identity Credentials
## Users' identity pool IDs
![](https://i.imgur.com/UI0uUcT.png)
## Get Temporary credentials w/ CLI
![](https://i.imgur.com/QIhPtGC.png)
# Examples
## Standard User request for resource their permissions allows
![](https://i.imgur.com/A78deIB.png)
![](https://i.imgur.com/Fyha6NR.png)
## Superdamin request on resource #1
![](https://i.imgur.com/l54ES3C.png)
## Standard Admin request for resource outside of their permissions 
![](https://i.imgur.com/x3CBHpO.png)
## Superadmin request on resource #2
![](https://i.imgur.com/TC0lEEI.png)
# Test yourself with Postman's AWS Signature
> Endpoint #1 (Should work for Standard Admin credentials)

`https://flt5sd48q6.execute-api.us-west-2.amazonaws.com/test/get`
> Endpoint #2 (Should only work for Superadmin credentials)

`https://flt5sd48q6.execute-api.us-west-2.amazonaws.com/test/testRolesPing`
> Standard credentials (Expires at 6:45 PM)

Access Key:`ASIA36RI7H2PCNUEBMN2`

Secret Key:`JqlUcDGlhTDbtA+p+W+jBj7WksxhMNBQbkPV1t22`

AWS Region: `us-west-2`

Session Token:
`AgoGb3JpZ2luEHUaCXVzLXdlc3QtMiKAAr7UMN/1NzzS+R4wKsQvKUNVLW4VNssqb/1gUpcgScCCODFsZOdSRz9y5drrW6XajpDG2X6kNGi5nIROKw7oCGY21TDm6XYHbKShBIQR2Z2A3EYOlcNDROgQuLedsQP6FHkujUap4793f7TzAbQemBGATQ6Dl7K4vyoeOkujidNKdS8PGHpSPc65hvdjycqSYgT1AVF8HYuoeYMJCwOnKSJqjb60Ft/6vaZeFwdsSlcZ7d/uiQMA6M1p3NDEmcOiq+RuO32i22NsYqDOakoOJJiRJMW8PXp47IHfYKXedCzz/2ZWw1l0r+WMPz+An+FTp6Ztf2SXJpNZfQ7pwBowylkqrwUIm///////////ARAAGgw4MjE0OTg0MjkwODYiDIIhVKyepRvJocUsgyqDBXhKFPpoeqJw3EEdtQQTXFcAwUjUa+0UPr5WmIf7g+p15fqmRg9GbZRATtcuEJ4fvBDcqEJaUGmsxzTJh1TsRZ5TfI4RHeAKkfam+gkGS+TOmODJ4ujJYHy31yb/I0yqkt6ZLKCo2ZcjsucS7t7BBBge8hStz7GG8BJErybei3Vb1QXh8U63brGjt916qiArOspo5JwxaqPFpi2/O9x/8Y+UAxFWBAZLHzZejY3cKxi+VUe/7wV1GiotXxhMr81oksSZJV3CjUZtjttHeFxwihQhYTaLnbr7zxcOzAvAJHRCzUwnMlaR3NOTbx94o4Fujp46lp8+gY6qbd6A7D9DSlC3TQgjTRi1W3TurVxIvi7i7KvJ6Pjub9XHLiLNQwAMmknMpGB2ZFx+C2G1T90PcFgFyiigWhV6z+IJm6Y9CsCtrEO+8tWP22r7TohTMXjpQK/KnPyklzQWlYttcDMl2jxwWpnF7RIfz1PSYwZWRQLCwGGI3DDRhw8xMspmhZP9nbt3Bkx3T6yKsmOR2P+p60t8whlGc/wwDlb0cgEPd2gqvdNlN62z7VbAe3uD+uyzNVrMxxIOq7ks5Ymoc5ZBFG+rWsqZ3AzVNzqn1KTElxNkx+vgSP1qbL6ftWLqj43P2V+XDYpW8so+XKx321A9wdfHE73zW8WQq2nCKf3b0CfZrm0vvTNwD20Bqq1nxEWsHzVGwGHRBjSBsTHeCcyzRwKzqcwx+p9Ayf8jRxyAAZiv6z6MHPC+BF38ao5E/lQDMpqVXZR5Hh1Jo9tjVkUL5x5TRaDZkbE7KLbTy0U1tj6iii/83h0ILOJjmPQqXzkoR8S+sIUunwQ68nGmr/Ray7diDScwu4W44wU=`

> Superadmin credentials (Expires at 6:45 PM)

Access Key:`ASIA36RI7H2PG5ECJOEX`

Secret Key:`RIewRBbIfm9DTFJ+us0YM4Ne6RMgg7rhpeCzu0d8`

AWS Region: `us-west-2`

Session Token:
`AgoGb3JpZ2luEHYaCXVzLXdlc3QtMiKAAjzzjm48GDXUyhtFTN2Fa9KgsXuQiLQy/tnu+VTdl6Sv3HecWP4EK3wpw9sFVBlz5UWOvnY5fPOAeyjPY2ScHPhcNwwiIF3sFKOilT7scwoIOx8QHWiPk8I5fYb/gwmcDzID6tvfPMNPNzrVwAfbKz2Gfvumhxv52rK0OMwOOn91m2K2YFTgSxiKJiQYXDp+LJvTPbvPx53rjYNWTqwCM3lMgDKZrI30reFWQr2YzT+oxUNhBsvA6o2ers+oyVeXRDC46+hAwQWwS8vUuTV5pwvciDho6OywinXWbYJKYAQ4gppPA405r1a6cdKesQokzr/mADRag/8w9fICJZxqH/UqrwUIm///////////ARAAGgw4MjE0OTg0MjkwODYiDFFEVw4Z/6qHP8H0DiqDBUtIXa08x+THE+LJNfGgedTqHmlWMkOoZvynvd4xtzQYTP/P/l2nvZKAaPwZCHV1VX6U2TGcz3etmuIzKBCbX7SrityhW6CNwQilQgJ5JmWySZtGR91F2jS06pmWo0B5Cv+dp0HTpf7LhvycQALVEi1FhEglPI0fTERPtEy1qVGRJ4Ux/3t0eMiZcftfiBPBNCO8uhZ8XPr0/yoSTQDOrjgzWyDOjny0rwdkMfBzGAqqjg9iqBcPFZwmk77lwaBOVgt4JNuZAQGreXVO7+drdYP/cqeU4LzaElpVUC/GH5bBHH/hCpoRW8S+Ifgj0PtuPREEWkhbfX1LzEPHjBs5fVRfsDPqabRmtoB+RsOP9sIZtCBXUxwV529K75xcqzfmd+JBILpnjdGZuEpyTSSEshms787lVXrH0YAmKqGWLsVNwFqjdpiIVhuEFHLw6oAxZBFm2lsv3w3/pEALTHPpCzOtxX2745gIK1copYBvvvKiq1WOaI/P3KC/plPfRhyURYAa2+G0veuWawOmzRYoKQeazealcJcvk/GJVnWyouP9HkudJ4kXLsiupnHj/spdSsexim+RHK8pfeIkfFEpO480IhRivMaod3BXFWJGNoOPuDmJ4dsFh+to9kHujtmlnli4VuI0HrYFmJj+orybA2brPEBU2D28nEzfkaGtpOQ/XZe4LNQe5H5sT6vgMgwCRzR4n4fuKkdnuNQDX+4NBsOu7KiQc3pWY5qlvNuRGFdOqVysqr90etfm464jmHGEFJJKL/4CKGwZ4CEb19K8P7GyqB4s8e0QGM9dFH5xPy6jcY49fNVGK0etMf392AHzuFcJLUItAf6U5qjCkjY+CeWp42cw+IW44wU=`