### Payment Process Description

* Access to Payment Form: The iframe will load a payment form in which the user must select the country.
* Country Selection: The user selects his/her country of residence.
* Available Payment Methods: Once the country is selected, the valid payment methods for that country and the currency that was sent will be displayed.
* Complete Payment: The user completes the payment form with the required information and proceeds to make the payment.
* Payment Notification: You must provide us with the URL where we will notify the status of the transaction.

### Integration URL

The URL that must be used to integrate the payment gateway into your website is the following:

|URL|
|:--- |
|https://domain.com/iframe/credit|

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
|https://domain.com/iframe/credit?token=your_generated_token&userId=10&currency=CLP&language=es_ES|

### Additional Notes
* Make sure to replace the token, userId, currency, and language values ​​with the values ​​provided for your specific integration.
* The iframe will automatically adapt to the content of the payment form. However, you can adjust the width and height to suit your needs.
