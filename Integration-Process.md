This wiki introduces how to implement the WideKYC SDK on and client-side mobile.

# Contents

- [SDK requirements](#sdk-requirements)
- [Android Integration](#android-integration)
- [IOS Integration](#ios-integration)


***


# SDK requirements
The WideKYC SDK supports both Android and iOS. To integrate the WideKYC SDK, ensure your mobile device system meets the following requirements:

* Operation system version must be Android 5 or later, or iOS 11 or later.
* Permissions of network and camera must be granted to the WideKYC SDK.

# Android Integration

## 1. Import the SDK

**a. Configure the maven repository**

Add the following maven repository configuration to the build.gradle file that is in your project root directory.

    maven {
         url 'https://maven.primecash.co.id/repository/maven-releases/'
    }

**b. Add the SDK dependency**

Add the SDK as a dependency in your module's (application-level) gradle file (usually app/build.gradle).

    implementation ('id.co.widetechnologies.component.mobile:widekyc:1.1.2'){transitive = true}

## 2. Get meta information

Use the `WKYC` class and its method `getMetaInfo` for transactions later. 

    WKYC wkyc = WKYC.getInstance(applicationContext);
    String metaInfo = WKYC.getMetaInfo(applicationContext); 

## 3. Initialize a transaction
Send a request that contains product code, service level and the meta-information to your (merchant) server to initialize a transaction. Then your (merchant) server needs to call the initialize API to obtain the configuration and return it to your (merchant) application.

## 4. Start the transaction flow

**a. Construct the `WKYCRequest` object with the config that is returned from the merchant server using the GSON library to easily map the result to `WKYCConfig` class**

    InitResponse initResponse = new Gson().fromJson(configurationJson.getString(Constants.CONTENT), InitResponse.class);
    WKYCRequest request = new WKYCRequest();
    request.wkycConfig = new Gson().fromJson(resultJson.getString("content"), WKYCConfig.class);
    request.clientConfig = new HashMap<>();
    request.clientConfig.put(WKYCConstants.LOCALE, WKYCConstants.LANG_EN);

**b. Start the transaction flow by calling the start method with the `WKYCRequest` object that is constructed in Step 4(a). You also need to override the callback functions to handle the transaction result.**

    WKYC wkyc = WKYC.getInstance(context);
    wkyc.start(request, new WideCallback() {
        @Override
        public void onCompleted(WKYCResponse response) {
           /** handle check result with given transactionId */
        }
        @Override
        public void onInterrupted(WKYCResponse response) {
           /** handle on process interrupted */
        }
        @Override
        public void onCancel(WKYCResponse response) {
           /** handle on user cancel the process */
        }
    });

The transaction result contains a result code that indicates the transaction flow status. If the end-user has completed the flow, the onCompleted method is invoked, where the transaction status needs to be synced with your (merchant) server and a double check needs to be started. Then your (merchant) server needs to call the checkResult API to get transaction details and return them to your (merchant) application. 

If the end-user has not completed the flow or client or server-side runtime error happens, the onInterrupted method is invoked, where related process logic needs to be implemented according to your business requirements.

And if the end-user canceled the process using the title back button or native back on their device, the onCancel method is invoked, where related process logic needs to be implemented according to your business requirements.

## 5. Customize UI

You can customize some aspects of WideKYC User Interface. We provide `config.json` that you can look up at :
   
    android/app/src/main/assets/;
    
You can change every value defined on `config.json` to suit your application styles. To Activate the Customized UI you can pass the config file name to `WKYCRequest` client config

    request.clientConfig.put(WKYCConstants.UI_CONFIG_PATH, "config.json");
 
## 6. (Optional) Handle ProGuard

If ProGuard is enabled in your android application, to ensure the WideKYC SDK can be invoked by your application successfully, add the following configuration to the project's confusing file：

    -dontwarn com.wide.mobile.widekyc.**
    -keep class com.wide.mobile.widekyc.**{
       <fields>;
       <methods>;
    }

# iOS Integration

## 1. Configure the SDK dependency
Extract widekyc.framework zip & Import to your project

**a. Add CocoaPods specs to your Podfile:**
   
   ```
   source "https://github.com/CocoaPods/Specs.git"
   ```

   
**b. Add the pod to your Podfile:**

   ```
   pod 'widekyc'
   ```

**c. And then run:**

   ```
   pod install
   ```

## 2. Get meta information
Use the `WKYC` class and its method `getMetaInfo` to get the meta information about the WideKYC SDK and the user's device. The meta information is used to initialize a transaction later.

    import widekyc & SwiftyJSON
    
    set variable for app:
   
    var wkyc = WKYC()]
    
    let json = JSON(wkyc.getMetaInfo())
    let metaInfo = String(data: try! JSONEncoder().encode(json), encoding: .utf8)

## 3. Initialize a transaction
Send a request that contains the meta-information to your (merchant) server to initialize a transaction. Then your (merchant) server needs to call the initialize API to obtain the configuration and return it to your (merchant) application.

## 4. Start the transaction flow

**a. Construct the `WKYCRequest` object with the config that is returned from the merchant server and map its result to `WKYCConfig` class**
        
    let request = WKYCRequest()
    request.wkycConfig = wkycConfig
    request.clientConfig = [WKYCConstants.LOCALE : "en-US"]


**b. Start the transaction flow by calling the start method with the `WKYCRequest` object that is constructed in Step 4(a). You also need to override the callback functions to handle the transaction result.**

     WKYC.sharedInstance.start(request: request,
          completeCallback: {
             # add your implementation
          }, 
          interruptCallback: { 
             # add your implementation
	  }, 
          cancelCallback: { 
             # add your implementation
          }
     )

The transaction result contains a result code that indicates the transaction flow status. If the end-user has completed the flow, the onCompleted method is invoked, where the transaction status needs to be synced with your (merchant) server and a double check needs to be started. Then your (merchant) server needs to call the checkResult API to get transaction details and return them to your (merchant) application. 

If the end-user has not completed the flow or client or server-side runtime error happens, the onInterrupted method is invoked, where related process logic needs to be implemented according to your business requirements.

And if the end-user canceled the process using the title back button or native back on their device, the onCancel method is invoked, where related process logic needs to be implemented according to your business requirements.

## 5. Customize UI

You can customize some aspects of WideKYC User Interface. We provide `config.json` that you can look up at :
   
    [YourProject]/Assets/;
    
You can change every value defined on `config.json` to suit your application styles. To Activate the Customized UI you can pass the config file name to `WKYCRequest` client config

    dictJson[WKYCConstants.UI_CONFIG_PATH] = "config.json"
    request.clientConfig = dictJson