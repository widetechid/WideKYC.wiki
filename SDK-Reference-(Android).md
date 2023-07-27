This wiki contains references for the Android SDK

# Contents

- [WKYCConstants](#WKYCConstants)
- [WKYC](#WKYC)
- [WKYCRequest](#WKYCRequest)
- [WKYCResponse](#WKYCResponse)
- [WKYCCallback](#WKYCCallback)
- [WKYCID](#WKYCID)

***

#  WKYCConstants
`public class WKYCConstants extends Object`

java.lang.Object 

      ↳  com.wide.mobile.widekyc.api.WKYCConstants

The WKYCConstants class is used to provide some constant values, which are used as keys for setting up the SDK input fields in all of the KYC processes.

##  Fields

| Field name                | Data type   | Description                        |
| ----------------------- |-----------| ---------------------------------|
| LOCALE                    | String      |  Standard clientConfig key that is used to represent active language, which is used by the WideKYC SDK. optional parameters of WKYCRequest Class.        |
| UI_CONFIG_PATH            | String      |  Standard clientConfig key that is used to represent the UI configuration file path.     |
| PROCESSED_IMAGE_PATH      | String      |  Standard WKYCResponse key that is used to represent processed image file path.    |
| LANG_EN                   | String      |  Standard LOCALE key that is used to represent the English language.   |
| LANG_ID                   | String      |  Standard LOCALE key that is used to represent the Indonesian language. |
| PRODUCT                   | String      |  Standard key that is used to represent the target product, which is used to initialize the WideKYC SDK. |
| TRX_ID                    | String      |  Standard WKYCResponse key that is used to represent the transaction id of the current process. |
| META_INFO                 | String      |  Standard key that is used to represent device meta info, which is used to initialize the WideKYC SDK. |
| SERVICE_LEVEL             | String      |  Standard key that is used to represent service level, which is used to initialize the WideKYC SDK. |
| PASSIVE_LIVENESS          | String      |  Standard key that is used to represent Passive Liveness product type:`00`. |
| ID_RECOGNIZE              | String      |  Standard key that is used to represent ID Recognize product type:`01`. |
| ID_VALIDATION             | String      |  Standard key that is used to represent ID Validation product type:`02`. |
| PASSPORT_RECOGNIZE              | String      |  Standard key that is used to represent ID Recognize product type:`03`. |
| KK_RECOGNIZE              | String      |  Standard key that is used to represent ID Recognize product type:`04`. |
| SL_PASSIVE_LIVENESS_ENT   | String      |  Standard key that is used to represent Passive Liveness Entry service level:`62000`. |
| SL_PASSIVE_LIVENESS_MED   | String      |  Standard key that is used to represent Passive Liveness Medium service level:`62001`. |
| SL_PASSIVE_LIVENESS_ADV   | String      |  Standard key that is used to represent Passive Liveness Advanced service level:`62002`. |
| SL_ID_RECOGNIZE_ENT       | String      |  Standard key that is used to represent ID Recognize Entry service level:`62010`. |
| SL_ID_RECOGNIZE_MED       | String      |  Standard key that is used to represent ID Recognize Medium service level:`62011`. |
| SL_ID_RECOGNIZE_ADV       | String      |  Standard key that is used to represent ID Recognize Advanced service level:`62012`. |
| SL_ID_VALIDATION_UI       | String      |  Standard key that is used to represent ID Validation UI service level:`62020`. |
| SL_ID_VALIDATION_API      | String      |  Standard key that is used to represent ID Recognize API service level:`62021`. |
| SL_PASSPORT_RECOGNIZE_ENT       | String      |  Standard key that is used to represent Passport Recognize Entry service level:`62030`. |
| SL_PASSPORT_RECOGNIZE_MED       | String      |  Standard key that is used to represent Passport Recognize Medium service level:`62031`. |
| SL_KK_RECOGNIZE_ENT       | String      |  Standard key that is used to represent Family Card Recognize Entry service level:`62040`. |
| ID_NIK                    | String      |  Standard key that is used to represent NIK, which is used by the WKYCID.       | 
| ID_NAME                   | String      |  Standard key that is used to represent Name, which is used by the WKYCID.       | 
| ID_BIRTHDATE              | String      |  Standard key that is used to represent Birthdate, which is used by the WKYCID.       | 
| ID_BIRTHPLACE             | String      |  Standard key that is used to represent Birthplace, which is used by the WKYCID.       | 
| ID_ADDRESS                | String      |  Standard key that is used to represent Address, which is used by the WKYCID.       | 
| ID_MOTHER_NAME            | String      |  Standard key that is used to represent Mother Name, which is used by the WKYCID.       | 
| ID_IMAGE                  | String      |  Standard key that is used to represent ID Image, which is used by the WKYCID.       | 
| PASSIVE_LIVENESS_IMAGE    | String      |  Standard key that is used to represent Selfie Image, which is used by the WKYCID.       | 

## Methods
_N/A_

***

#  WKYC
`public class WKYC extends Object`

java.lang.Object 

      ↳  com.wide.mobile.widekyc.api.WKYC

This class provides static utility methods for generating meta information, and a helper to start WideKYC SDK.  

##  Fields
_N/A_

## Methods
### 1. getMetaInfo
`public static String getMetaInfo(Context context)` 

Generates WideKYC SDK meta-information, which is used for server-side transaction initialization.

**Parameters** 

| Parameter name          | Data type   | Description                        |
| ----------------------- |-------------| -----------------------------------|
| context                 | Context     |  Specifies the context of the application package that implements this class.        |


**Returns** 

The WideKYC SDK meta information.

**Throws**

_N/A_

### 2. getInstance
`public static WKYC getInstance()` 

Returns the `WKYC` instance.

**Parameters** 

_N/A_

**Returns** 

| Data type   | Description              |
|-------------| -------------------------|
| WKYC        |  The WKYC instance.      |

**Throws**

_N/A_

### 3. start
`public void start(WKYCRequest request, WKYCCallback callback)` 

Launches the WideKYC SDK.

**Parameters** 

| Parameter name   | Data type   | Description                        |
| ---------------- |-------------| -----------------------------------|
| request          | WKYCRequest  |  Specifies the description of the WideKYC SDK to start. For more information see WKYCRequest. |
| callback         | WKYCCallback |  Called when the SDK transaction ends. For more information see WKYCCallback.                 |

**Returns** 

_N/A_

**Throws**

_N/A_

***

#  WKYCRequest
`public class WKYCRequest extends Object`

java.lang.Object 

      ↳  com.wide.mobile.widekyc.api.WKYCRequest

This class is an abstract description of an operation to be performed, which can be used with WKYC class to launch the WideKYC SDK. 

##  Fields

| Field name     | Data type   | Description                        |
| -------------- |-------------| ---------------------------------|
| wkycConfig     | WKYCConfig  |  Specifies the configuration information that is used to start the WideKYC SDK. The information is generated by the WideKYC server when the merchant calls the initialize API.        |
| clientConfig   | HashMap     |  Specifies the configuration information of the merchant, including the locale, and UI config path. You can use the WKYCCOnstant class to specify the information in clientConfig, for example: `request.clientConfig.put(WKYCConstants.LOCALE, WKYCConstants.LANG_ID)`.|
| wkycid         | WKYCID      |  Specifies the ID information that is used to start the ID Validation Product.    |

**ClientConfig Parameters** 

| Parameter name          | Data type     | Description                        |
| ----------------------- |---------------| -----------------------------------|
| WKYCConstants.LOCALE                | String  |  The preferred language to choose from UI Config (available: "en", "id.      |
| WKYCConstants.FLAT_SURFACE_ONLY     | Boolean |  ID/Passport/Family Card Recognize assistance to only capture on a flat surface.     |
| WKYCConstants.UI_CONFIG_PATH        | String  |  File name for UI Config.      |


## Methods
_N/A_


***

#  WKYCResponse
`public class WKYCResponse extends Object`

java.lang.Object 

      ↳  com.wide.mobile.widekyc.api.WKYCResponse

The result of the WideKYC SDK. 

##  Fields

| Field name     | Data type   | Description                        |
| -------------- |-------------| ---------------------------------|
| status    | String     |  Specifies the result status that is returned by the WideKYC SDK.        |
| message   | String     |  Specifies the result message that is returned by the WideKYC SDK.       |
| data      | JSONObject |  Specifies the result data that is returned by the WideKYC SDK.          |
## Methods
_N/A_

***

#  WKYCCallback
`public interface WKYCCallback`

     com.wide.mobile.widekyc.api.WKYCCallback

##  Fields
_N/A_

## Methods
### 1. onComplete
`public abstract void onComplete(WKYCResponse response)` 

This callback method is triggered after the WideKYC process is completed.

**Parameters** 

| Parameter name          | Data type     | Description                        |
| ----------------------- |---------------| -----------------------------------|
| response                | WKYCResponse  |  The description of the WideKYC SDK response. For more information see WKYCResponse.      |


**Returns** 

_N/A_

**Throws**

_N/A_

### 2. onInterrupted
`public abstract void onInterrupted(WKYCResponse response)` 

This callback method is triggered when there is an issue with the WideKYC process.

**Parameters** 

| Parameter name          | Data type     | Description                        |
| ----------------------- |---------------| -----------------------------------|
| response                | WKYCResponse  |  The description of the WideKYC SDK response. For more information see WKYCResponse.      |


**Returns** 

_N/A_

**Throws**

_N/A_

### 3. onCancel
`public abstract void onCancel(WKYCResponse response)` 

This callback method is triggered when the user clicks Cancel to exit the SDK.

**Parameters** 

| Parameter name          | Data type     | Description                        |
| ----------------------- |---------------| -----------------------------------|
| response                | WKYCResponse  |  The description of the WideKYC SDK response. For more information see WKYCResponse.      |


**Returns** 

_N/A_

**Throws**

_N/A_


***

#  WKYCID
`public class WKYCID extends Object`

java.lang.Object 

      ↳  com.wide.mobile.widekyc.api.WKYCID

This class provides a container for user ID information used on ID Validation Products.  

##  Fields
| Fields name            | Data type   | Description                        |
| ---------------------- |-------------| -----------------------------------|
| nik                    | String      |  Specifies the NIK (Id Number) of the user ID.       | 
| name                   | String      |  Specifies the name (Id Number) of the user ID.       | 
| birthdate              | String      |  Specifies the birthdate (Id Number) of the user ID.       | 
| birthplace             | String      |  Specifies the birthplace (Id Number) of the user ID.       | 
| address                | String      |  Specifies the address (Id Number) of the user ID.       | 
| motherName             | String      |  Specifies the motherName (Id Number) of user ID.       | 
| faceCaptureImage       | String      |  Specifies the captured photo of the user's face.       | 

## Methods
### 1. getParams
`public JSONObject getParams()` 

Generates JSONObject of User ID Field provided.

**Parameters** 

_N/A_

**Returns** 

All User ID Information. Used on the internal ID Validation process.

**Throws**

_N/A_

### 2. getBasicInformation
`public String getBasicInformation()` 

Generates String information of the basic User ID Field provided.

**Parameters** 

_N/A_

**Returns** 

Basic information of the User ID. Used on the internal ID Validation process.

**Throws**

_N/A_


***
