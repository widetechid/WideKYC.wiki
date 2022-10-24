# 1. Initialize to Merchant
Every merchant must have merchant server that will send data to merchant app and PrismaGateway. Merchant server must have an API that will be used by merchant app to initialize request. The URL of the API is defined by merchant. In this document, the example of the URL is http://34.101.86.149:8081/initMerchant.
## 1.1. URL
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | http://34.101.86.149:8081/initMerchant |  
## 1.2. Request Header
This API does not have request header.
m
## 1.3. Request Body
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|:----------------------------------------------------------------:|
| product         | Integer         |  Yes    |Product code. Available values:
                                               00 = Liveness Detection
                                               01 = ID Recognize
                                               02 = ID Validation
| serviceLevel    | String          |  Yes    |Service level type based on the chosen product. Available values: |
| metaInfo        | String          |  Yes    |Service level type based on the chosen product. Available values: |
