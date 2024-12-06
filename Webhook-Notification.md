Transaction notifications are intended to notify the client's platform when the deposit was successful or the withdrawal was paid to the user.

This request is sent from the Payments API, once the user has completed the payment through the iframe, to the endpoint configured by the client to receive the information.


### Endpoint
|Method|URL|
|:---: |:--- |
|POST|Customer defined URL|

### Headers
|Name|Type|Mandatory|Default|Description|
|:--- |:---: |:---: |:--- |:--- |
|Accept|string|Yes|application/json|Content type header. The default value should not be modified.|

### Parameters
|Name|Type|Description|Value
|:--- |:---: |:--- |:--- |
|success|boolean|Indicates whether the transaction was successful or not.| true/false |
|status|string|Indicates the current status of the transaction.| "pending" / "processing" / "approved" / "rejected" |
|transaction|array|Transaction information.| Array |

### Transaction data specification
|Name|Type|Description|
|:--- |:---: |:--- |
|id|integer|Unique ID of the transaction.|
|user_id|integer|User ID on the client platform.|
|currency|string|Transaction currency.|
|transaction_type|integer|Type of transaction. [See transaction types table.](https://github.com/MixerGaming/Payments-API/wiki/3.4.-Transaction-types)|
|amount|float|Transaction amount.|
|payment_method|integer|Payment method ID. [See payment methods list.](https://github.com/MixerGaming/Payments-API/wiki/2.1.-List-of-payment-methods)|

### Example Webhook Notification

```
{
    "success": true,
    "status": "approved",
    "transaction": {
      "id": 884,
      "user_id": 10,
      "currency": "CLP",
      "transaction_type": 1,
      "amount": "1",
      "payment_method": 46
    }
}
```