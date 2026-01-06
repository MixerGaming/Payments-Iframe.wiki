# Introduction

This guide provides the necessary instructions to integrate the payment iframe into your commerce. Make sure to follow all the steps to ensure a successful integration.

## New Features

- Added a daily/weekly/monthly limit system on deposit/withdrawal amounts. It is optional and applicable depending on the payment method, currency and transaction type (deposit or withdrawal)

## Improvements

- Implemented a security layer in the sending of parameters through query parameters.

## 📌 Step 1: Prepare Data

To integrate the iframe, it is necessary to encrypt a series of mandatory data, and format it as a json object:

For payin:

Name | Mandatory | Description
-- | -- | --
userId | Yes | The ID of the user who is making the payment.
currency | Yes | The currency in which the payment will be made in ISO format (for example, CLP).
language | Yes | The language of the payment form (for example, en_ES).
name | Yes | User name on the client platform.
last_name | Yes | User lastname on the client platform.
dni | Yes | User identification on the client platform.
country | Yes | User country iso on the client platform (Alpha-2 code).
currency_exchange | No | Currency used to make the conversion if necessary.
daily_limit | No | Daily limit amount.
weekly_limit | No | Weekly limit amount.
monthly_limit | No | Monthly limit amount.

For payout:

Name | Mandatory | Description
-- | -- | --
userId | Yes | The ID of the user who is making the payment.
currency | Yes | The currency in which the payment will be made in ISO format (for example, CLP).
language | Yes | The language of the payment form (for example, en_ES).
name | Yes | User name on the client platform.
last_name | Yes | User lastname on the client platform.
dni | Yes | User identification on the client platform.
country | Yes | User country iso on the client platform (Alpha-2 code).
currency_exchange | No | Currency used to make the conversion if necessary.
daily_limit | No | Daily limit amount.
weekly_limit | No | Weekly limit amount.
monthly_limit | No | Monthly limit amount.

Example:

```
{
 "userId": 10,
 "currency": "PYG",
 "language": "es_ES",
 "name": "user",
 "last_name": "test",
 "country": "PY",
 "id": 29506097
}
```


## 🔐 Step 2: Encrypt data

As a security layer, the data must be encrypted with the AES 256 CBC algorithm.

- **Algorithm:** AES-256-CBC
- **Secret key:** Provided by the integration team.
- **Initialization vector (IV):** Must be generated randomly by the user.

### IV generation

The IV must be a random 16-byte value in each encryption. Example:

#### Python
```python
import os
iv = os.urandom(16) # Generates a 16-byte IV
```

#### Node
```javascript
const crypto = require('crypto');
const iv = crypto.randomBytes(16); // Generates a 16-byte IV
```

#### Php
```php
$iv = random_bytes(16);
```

### Data encryption

Here are examples of how to encrypt data using AES-256-CBC:

```php
$data = [
"userId" => 10,
"currency" => "PYG",
"language" => "es_ES",
"name" => "user",
"last_name" => "test",
"country" => "PY",
"dni" => 1111111
];

$key = hex2bin("key_provided_by_integration_team"); ​​// Converts the hexadecimal key to binary
$iv = random_bytes(16); // create a random 16-bit initialization vector

//Encryption
$ciphertext = openssl_encrypt(json_encode($data), 'aes-256-cbc', $key, OPENSSL_RAW_DATA, $iv);

// Concatenate the IV with the ciphertext
$concatenated = $iv . $ciphertext;

// Convert to hexadecimal for storage or transmission
$hexConcatenated = bin2hex($concatenated);

return response()->json(['encrypted_data' => $hexConcatenated]);
```

The result should be the concatenated data in hexadecimal, where the first value is the initialization vector along with the encrypted data.

## Step 3: Create Iframe URL

The iframe URL is set as follows:

#### 🌐 Domain
Credit:
https://domain.com/iframe/payin

Debit:
https://domain.com/iframe/payout

### 🔗 Query Params
| Parameter | Description |
|-----------|------------|
| `client` | Provided by the integration team. |
| `data` | Concatenated key obtained after encryption. |

### 📌 Example URL
```plaintext
https://domain.com/iframe/payin?client=1&data=9234234234dc277afb863d0780e31e9145a377753940f6160fc5ccb6ef244699a6de6833e7ac2d6409b5060930949cd49cb7a68413140dbe97c323ca70079cbcbce20ca6eb261eb45fc85d94a333163a52350e0625e2fd0bf864a8d31c49e256933da01740de945960e6be3feec35638a660b5180debcac0759b844a86157d822bb466ecec0be34f2cfa90a2
```

📌 Note:

Make sure to replace client and data with the correct values ​​before generating the URL.
The key in data must be generated and encrypted according to the previous instructions.