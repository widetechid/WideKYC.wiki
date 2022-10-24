# 1. Initialize to Merchant
Every merchant must have merchant server that will send data to merchant app and PrismaGateway. Merchant server must have an API that will be used by merchant app to initialize request. The URL of the API is defined by merchant. In this document, the example of the URL is 
http://34.101.86.149:8081/initMerchant
## 1.1. URL
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | http://34.101.86.149:8081/initMerchant |  
## 1.2. Request Header
This API does not have request header.
## 1.3. Request Body
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| product         | Integer         |  Yes    |Product code. Available values:<br/>00 = Liveness Detection<br/>01 = ID Recognize<br/>02 = ID Validation
| serviceLevel    | String          |  Yes    |Service level type based on the chosen product. Available values: |
| metaInfo        | String          |  Yes    |Service level type based on the chosen product. Available values: |
## 1.4. Sample Data
### 1.4.1. Successful
Request:<br/>
```json
{
   "product":"00",
   "serviceLevel":"62000",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}"
}

```