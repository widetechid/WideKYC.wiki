# 1. Initialize to Merchant
Every merchant must have merchant server that will send data to merchant app and PrismaGateway. Merchant server must have an API that will be used by merchant app to initialize request. The URL of the API is defined by merchant. In this document, the example of the URL is http://34.101.86.149:8081/initMerchant.
## 1.1. URL
| Method       | URL       | 
| :----------------: |:------------------:|
| POST                 | http://34.101.86.149:8081/initMerchant |  
## 1.2. Request Header
This API does not have request header.
## 1.3. Request Body
| Product Type       | Product Name       | Description                          |
| :----------------: |:------------------:|:------------------------------------:|
| 00                 | Liveness Detection |  Liveness Detection of Selfie Photo. |
| 01                 | Id Recognize       |  OCR of eKTP.                        |
| 02                 | Id Validation      |  Id Validation by Dukcapil - Population and Civil Registration Agency. |
| 06                 | RealID             |  _(beta)_ ID Recognize -> Liveness Detection -> ID Validation.         |