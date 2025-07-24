Basic Use Case: 

Deploy LB Configurations with custom WAF policies to F5 distributed cloud. 

Note: 

This is just a rough explanation of my code for a project which is hosted in AWS. 

Service using AWS components: 

* EC2
* VPC Endpoints
* API Gateway
* Lambda
* F5 Distributed Cloud API


Workflow: 


* User completes HTML form in UI
* POST submits JSON of a LB definition
* NGINX does Proxy pass for the POST to API Gateway 
* API Gateway forwards the request to relevant Lambda Function
* AWS Lambda uses Classes and OO concepts to build a REST payload and submit the request to XC 

 