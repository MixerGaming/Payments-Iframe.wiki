### Withdrawal Process Description

This documentation outlines the withdrawal process flow through the Mixergaming platform, specifically focusing on the iframe integration. The completion of this feature is expected in approximately two weeks.

* Access to Payment Form: The iframe will load a payment form in which the user must select the country.
* Country Selection: The user selects his/her country of residence.
* Available Payment Methods: Once the country is selected, the valid payment methods for that country and the currency that was sent will be displayed.
* Completing and Submitting the Withdrawal Form: The end user fills out the withdrawal form within the iframe and submits it. This form includes necessary information such as the amount to withdraw and account details.
* Notification to the Merchant: Once the form is submitted, Mixergaming sends a notification to the merchant. This notification informs that a withdrawal request has been registered and provides relevant details.
* Registering the Withdrawal Request: The merchant must register this withdrawal request in their platform or Back Office (BO). This registration is crucial for validating the data provided by the user, blocking the corresponding balance, and processing the request.
* Processing the Withdrawal: When the merchant is ready to process the withdrawal, they must make a call to the following API: POST https://github.com/MixerGaming/Payments-API/wiki/3.2.1-Process-Withdrawals
* Notification of Withdrawal Status: At the end of the process, if the withdrawal is successfully processed by the payment provider, the merchant will be notified of its status via a webhook. This allows the merchant to update their system with the most recent information regarding the transaction.


### Integration URL

The URL that must be used to integrate the payment gateway into your website is the following:

|URL|
|:--- |
|https://domain.com/iframe/debit|

### Query Parameters

|Name|Mandatory|Description|
|:--- |:---: |:--- |
|token|Yes|To generate the payment form, you need to send an authentication token in the URL. This token is generated in the backend of your application and contains the information needed to process the payment. [**How to generate authentication token.**](https://github.com/MixerGaming/Payments-API/wiki/1.-Login-to-the-API).|
|userId|Yes|The ID of the user who is making the payment.|
|currency|Yes|The currency in which the payment will be made in format ISO(for example, CLP).|
|language|Yes|The language of the payment form (for example, en_ES).|
|name|Yes|User name on the client platform.|
|last_name|Yes|User lastname on the client platform.|
|dni|Yes|User identification on the client platform.|
|country|Yes|User country iso on the client platform(Alpha-2 code).|

### Example URL
Here is an example of the full URL with the required parameters:
|URL|
|:--- |
|https://domain.com/iframe/debit?token=your_generated_token&userId=10&currency=CLP&language=es_ES&name=test&last_name=test|

### Additional Notes
* Make sure to replace the token, userId, currency, language, name and lastname values ​​with the values ​​provided for your specific integration.
* The iframe will automatically adapt to the content of the payment form. However, you can adjust the width and height to suit your needs.
