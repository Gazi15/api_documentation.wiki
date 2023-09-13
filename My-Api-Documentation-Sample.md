This is the technical writing portfolio


# Sample Stripe API Documentation
## Introduction
-> What is Stripe, What is this API all about 

## How to connect to Stripe API
To connect to Stripe API, you need to use the x url
You also need to register for an account on stripe.com

## How to Authenticate to Stripe API
Stripe APU supports the following types of authentication:
- bareer token ...

## Request and Responses of the Stripe API
What at the requests you can use 
...What can you expect as a response
...200 OK...
400 Bad Request...

## Functionality
What you can do with given API

As a developer using api you can:
- Check the balance on a credit card...
### Balance
You can use the balance request to find out the amount of money in credit card

**GET **operation is possible only for this request!
End-point for this operation:
****{{baseUrl}}/v1/balance****

### Responses
Responses will return standard codes:

Code: `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

### Parameters:

`parameter1 `- this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...

