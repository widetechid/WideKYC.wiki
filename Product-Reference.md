This wiki contains Product References of WideKYC SDK

# Contents

- [Product Type](#product-type)
- [Service Level](#service-level)


***
# Product Type
The following table shows the list of available product types of WideKYC SDK.

| Product Type       | Product Name       | Description                          |
| :----------------: |:------------------:|:------------------------------------:|
| 00                 | Liveness Detection |  Liveness Detection of Selfie Photo. |
| 01                 | Id Recognize       |  OCR of eKTP.                        |
| 02                 | Id Validation      |  Id Validation by Dukcapil - Population and Civil Registration Agency. |
| 03                 | Passport Recognize       |  OCR of Passport.                        |
| 04                 | Family Card Recognize       |  OCR of Family Card.                        |

# Service Level 
The following table shows the service level types that are supported by the WideKYC SDK APIs and the corresponding validation & behavior that are returned/processed for each service level type.

| Product            | Service Level     | Description                        |
| :----------------: |:-----------------:|:----------------------------------:|
| Liveness Detection | 62000             |  No SDK Validation.                |
|                    | 62001             |  Medium liveness validation.       |
|                    | 62002             |  Advanced liveness validation.     |
| Id Recognize       | 62010             |  No SDK Validation.                |
|                    | 62011             |  Medium Id Recognize validation.   |
|                    | 62012             |  Advanced Id Recognize validation. |
| Id Validation      | 62020             |  Id Validation with UI.            |
|                    | 62021             |  Id Validation non UI.             |
| Passport Recognize      | 62030             |  No SDK Validation.            |
|                    | 62031             |  Medium Passport Recognize validation.             |
| Family Card Recognize      | 62040             |  No SDK Validation.               |
