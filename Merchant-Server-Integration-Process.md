# Merchant Server Integration Process
This wiki introduces how to set up a simple merchant server for WideKYC SDK.

## Contents

- [Merchant Server Requirements](#merchant-server-requirements)
- [Merchant Server Integration](#merchant-server-integration)

***


### Merchant Server Requirements
To deploy this simple merchant server, you will need the following requirements:

* Java 8 or later.
* Apache Maven 3.8 or later.

### Merchant Server Integration

**1. Update HttpURLConnection.java file**
a. replace `<widekyc_server_url>` with WideKYC API server URL provided on the client portal
b. replace `<client_token>` with the token provided on the client portal

**2. Build the Server**
Build merchant-server example by running the command 

    mvn package

**3. Run the Server**
Run the server from the target folder generated from the previous step by running this command


    java -jar merchant-server-0.0.1-SNAPSHOT
