This wiki contains API Documentation for WideKYC Aggregator

# Contents

[1. Initialize to Merchant Server (Customized by Merchant)](#1-initialize-to-merchant-server-customized-by-merchant)<br/>
&nbsp;&nbsp;&nbsp;[1.1. URL](#initialize-to-merchant-url)<br/>
&nbsp;&nbsp;&nbsp;[1.2. Request Header](#initialize-to-merchant-request-header)<br/>
&nbsp;&nbsp;&nbsp;[1.3. Request Body](#initialize-to-merchant-request-body)<br/>
&nbsp;&nbsp;&nbsp;[1.4. Sample Data](#initialize-to-merchant-sample-data)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.4.1. Successful](#initialize-to-merchant-successful)<br/>
[2. Initialize to WideKYC Gateway](#2-initialize-to-widekyc-gateway)<br/>
&nbsp;&nbsp;&nbsp;[2.1. URL](#initialize-to-widekyc-gateway-URL)<br/>
&nbsp;&nbsp;&nbsp;[2.2. Request Header](#initialize-to-widekyc-gateway-request-header)<br/>
&nbsp;&nbsp;&nbsp;[2.3. Request Body](#initialize-to-widekyc-gateway-request-body)<br/>
&nbsp;&nbsp;&nbsp;[2.4. Sample Data](#initialize-to-widekyc-gateway-sample-data)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.1. Successful](#initialize-to-widekyc-gateway-successful)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.2. Product is Not Activated](#initialize-to-widekyc-gateway-product-is-not-activated)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.3. Has Exceeded Subscription Quota](#initialize-to-widekyc-gateway-has-exceeded-subscription-quota)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.4. Finance Administrator Has Not Approved the Product Request](#initialize-to-widekyc-gateway-finance-administrator-has-not-approved-the-product-request)<br/>
[3. Check Result](#3-check-result)<br/>
&nbsp;&nbsp;&nbsp;[3.1. URL](#check-result-URL)<br/>
&nbsp;&nbsp;&nbsp;[3.2. Request Header](#check-result-request-header)<br/>
&nbsp;&nbsp;&nbsp;[3.3. Request Body](#check-result-request-body)<br/>
&nbsp;&nbsp;&nbsp;[3.4. Sample Data](#check-result-sample-data)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.4.1. Successful](#check-result-successful)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.4.2. Trx ID Has Exceeded Expiration Time](#check-result-service-is-expired)<br/>
[General Error Response](#general-error-response)<br/>

# 1. Initialize to Merchant Server (Customized by Merchant) <a name="1-initialize-to-merchant-server-customized-by-merchant"></a>
Every merchant must have merchant server that will send data to merchant app and WideKYC Gateway. Merchant server must have an API that will be used by merchant app to initialize request. The URL, request, and response are defined by merchant. Below is the provided example that later can be customized by merchant based on their requirements.
## 1.1. URL <a name="initialize-to-merchant-url"></a>
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | &lt;server-url&gt;/initMerchant |  
## 1.2. Request Header <a name="initialize-to-merchant-request-header"></a>
N/A
## 1.3. Request Body <a name="initialize-to-merchant-request-body"></a>
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| product         | Integer         |  Yes    |Product code. Available values:<br/>00 = Liveness Detection<br/>01 = ID Recognize<br/>02 = ID Validation |
| serviceLevel    | Integer          |  Yes    |Service level type based on the chosen product. Available values: <br/>-For Liveness Detection:<br/>62000 = Medium liveness validation<br/>62001 = Advanced liveness validation<br/>-For ID Recognize:<br/>62010 = No SDK validation<br/>62011 = Medium ID Recognize validation<br/>62012 = Advanced ID Recognize validation<br/>-For ID Validation:<br/>62020 = ID Validation with UI<br/>62021 = ID Validation non UI |
| metaInfo        | String          |  Yes    |Device meta info |
## 1.4. Sample Data <a name="initialize-to-merchant-sample-data"></a>
### 1.4.1. Successful <a name="initialize-to-merchant-successful"></a>
Request:<br/>
```json
{
   "product":"00",
   "serviceLevel":"62000",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}"
}

```
Response:<br/>
```json
{
    "statusCode": "SUCCESSFUL",
    "content": {
        "trxId": "OWI0OWI4ZGEtODgxOC00MTE2LWJjMGQtYTk1YTc3MzllMDkyLjIwMjIxMDI0MTI0OTAxNDUxNg==",
        "product": "00",
        "gatewayUrl": "http://34.101.86.149:9090/api/start",
        "serviceLevel": "62000"
    }
}

```
Status Code:<br/>
```json
200
```
# 2. Initialize to WideKYC Gateway
After merchant app has initialized request to merchant server then merchant server will process the request to WideKYC Gateway.
## 2.1. URL <a name="initialize-to-widekyc-gateway-URL"></a>
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | &lt;server-url&gt;/api/initialize |  
## 2.2. Request Header <a name="initialize-to-widekyc-gateway-request-header"></a>
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| token           | String          |  Yes    |Access token of each merchant. Access token can be obtained from portal after merchant has registered to portal and has been approved by Finance Administrator |
| Content-Type    | String          |  Yes    |Content type of the request. Fill the value with “application/json” |
## 2.3. Request Body <a name="initialize-to-widekyc-gateway-request-body"></a>
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| product         | Integer         |  Yes    |Product code. Available values:<br/>00 = Liveness Detection<br/>01 = ID Recognize<br/>02 = ID Validation |
| serviceLevel    | Integer         |  Yes    |Service level type based on the chosen product. Available values: <br/>-For Liveness Detection:<br/>62000 = Medium liveness validation<br/>62001 = Advanced liveness validation<br/>-For ID Recognize:<br/>62010 = No SDK validation<br/>62011 = Medium ID Recognize validation<br/>62012 = Advanced ID Recognize validation<br/>-For ID Validation:<br/>62020 = ID Validation with UI<br/>62021 = ID Validation non UI |
| metaInfo        | String          |  Yes    |Device meta info |
| channel        | String          |  No    |Channel where the request is coming from. If the value is not filled then the channel is SDK |
| transactionRefNo        | Integer          |  Yes    | Transaction reference number that is generated by merchant server |
## 2.4. Sample Data <a name="initialize-to-widekyc-gateway-sample-data"></a>
### 2.4.1. Successful <a name="initialize-to-widekyc-gateway-successful"></a>
Request:<br/>
```json
{
   "product":"00",
   "serviceLevel":"62000",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}",
   "channel" : "SDK",
   "transactionRefNo" : "111"
}
```
Response:<br/>
```json
{
    "statusCode": "SUCCESSFUL",
    "content": {
        "trxId": "YzVhMTdiNmEtYTUwNi00NmRjLWI1M2YtYjhjNDg1MGYwODJhLjIwMjIxMDI1MTIzMDAxNDU5Nw==",
        "product": "00",
        "gatewayUrl": "http://34.101.86.149:9090/api/start",
        "serviceLevel": "62000",
        "transactionRefNo": "111"
    }
}
```
Status Code:<br/>
```json
200
```

### 2.4.2. Product is Not Activated <a name="initialize-to-widekyc-gateway-product-is-not-activated"></a>
Request:<br/>
```json
{
   "product":"00",
   "serviceLevel":"62000",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}",
   "channel" : "SDK",
   "transactionRefNo" : "444"
}
```
Response:<br/>
```json
{
    "statusCode": "ERROR",
    "responseStatusDetails": [
        {
            "description": "Product is not activated. Please Check Available Products in Manage Product Menu",
            "type": "Exception"
        }
    ]
}
```
Status Code:<br/>
```json
200
```
### 2.4.3. Has Exceeded Subscription Quota <a name="initialize-to-widekyc-gateway-has-exceeded-subscription-quota"></a>
Request:<br/>
```json
{
   "product":"02",
   "serviceLevel":"62020",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}",
   "channel" : "SDK",
   "transactionRefNo" : "1122"
}
```
Response:<br/>
```json
{
    "statusCode": "ERROR",
    "responseStatusDetails": [
        {
            "description": "Quota Exceeded",
            "type": "Exception"
        }
    ]
}
```
Status Code:<br/>
```json
200
```
### 2.4.4. Finance Administrator Has Not Approved the Product Request <a name="initialize-to-widekyc-gateway-finance-administrator-has-not-approved-the-product-request"></a>
Request:<br/>
```json
{
   "product":"02",
   "serviceLevel":"62020",
   "metaInfo":"{\"deviceId\":\"eb2a3288-961b-4118-a394-c1bb97ca4973\",\"getDeviceType\":\"android\",\"getDeviceModel\":\"sdk_gphone_x86\",\"getAppName\":\"com.wide.mobile.kyc\",\"getAppVersion\":\"1.0\",\"getOsVersion\":\"11\"}",
   "channel" : "SDK",
   "transactionRefNo" : "555"
}
```
Response:<br/>
```json
{
    "statusCode": "ERROR",
    "responseStatusDetails": [
        {
            "description": "Product is not activated yet by Admin",
            "type": "Exception"
        }
    ]
}
```
Status Code:<br/>
```json
200
```

# 3. Check Result
After the product has finished to be used, the result will be checked. Merchant server will send the request to WideKYC Gateway. Before consuming this API, make sure WideKYC SDK has been started/launched.
## 3.1. URL <a name="check-result-URL"></a>
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | &lt;server-url&gt;/api/checkResult |  
## 3.2. Request Header <a name="check-result-request-header"></a>
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| token           | String          |  Yes    |Access token of each merchant. Access token can be obtained from portal after merchant has registered to portal and has been approved by Finance Administrator |
| Content-Type    | String          |  Yes    |Content type of the request. Fill the value with “application/json” |
## 3.3. Request Body <a name="check-result-request-body"></a>
| Parameter       | Data Type       | Required| Description                                                      |
| :-------------: |:---------------:|:-------:|------------------------------------------------------------------|
| trxId           | String          |  Yes    |Transaction ID to process the product that is generated by WideKYC Gateway |
## 3.4. Sample Data <a name="check-result-sample-data"></a>
### 3.4.1. Successful <a name="check-result-successful"></a>
Request:<br/>
```json
{  "trxId":"YzllNzcwZjctNWMzMy00Nzk3LTgwNTUtYzA4N2YwNzYzODcwLjIwMjIxMDI2MTEwNzAxNDY5MA=="
}

```
Response:<br/>
```json
{
    "statusCode": "SUCCESSFUL",
    "content": {
        "result": {
            "timestamp": "2022-10-26 11:07:36.0",
            "status": 200,
            "errors": {
                "identity_photo": "invalid"
            },
            "data": {
                "name": true,
                "birthdate": true,
                "birthplace": true,
                "address": "JL. S*L*M*T, P*R*M*H*N R*NC*B*L* N*. 41",
                "selfie_photo": 78.6
            },
            "ref_id": "202210261107014690",
            "transactionRefNo": "1166"
        }
    }
}
```
Status Code:<br/>
```json
200
```



### 3.4.2. Trx ID Has Exceeded Expiration Time <a name="check-result-service-is-expired"></a>
Request:<br/>
```json
{  "trxId":"ZDNjZDIyMWEtYWVhMy00YjA3LThlOWQtZjI0ZTZhMWMzYWI1LjIwMjIwNzA3MTMxNjAwOTg5Mw=="
}

```
Response:<br/>
```json
{
    "statusCode": "ERROR",
    "responseStatusDetails": [
        {
            "description": "error service already expired ",
            "type": "Exception"
        }
    ]
}

```
Status Code:<br/>
```json
200
```

# General Error Response
WideKYC uses HTTP status code to indicate the error status. The details of the status codes and their descriptions can be seen below:
| Status Code       | Description       | 
| :----------------: |------------------|
| 200                 | OK – Response is either successful or not successful while throwing exception. |  
| 401                 | Unauthorized – Client does not have authorization to consume WideKYC’s API. |  
| 404                 | Not Found – URL is not available. |  
| 500                 | Internal Server Error – Something went wrong on the server. Please contact support. |  
| 503                 | Service Unavailable – Server cannot handle request temporarily due to maintenance or overload. |  
| 504                 | Gateway Timeout – Server that acts as gateway or proxy did not receive response in time from the upstream server. | 

If the status code is 200, parameter <code>statusCode</code> is always included in the response body to show whether the response is successful or error.
| Parameter       | Description       | 
| :----------------: |------------------|
| <code>statusCode</code>                 | If the value is SUCCESSFUL then the response is successful. If the value is ERROR then the response is error. | 