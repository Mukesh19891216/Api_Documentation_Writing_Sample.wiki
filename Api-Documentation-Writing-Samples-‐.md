This is the Technical writing portfolio of Mukesh Kumar.

# Samples Stripe API Documentation
## Introduction
> Why do we need API?
> How to Access API

* Go to: https://dashboard.stripe.com/test/dashboard

* In the _Search_ field, type **API keys**, now select Developers>API keys from the dropdown lists.

* Under Standard keys page, in the **Secret key** row, click **Reveal test key**. 

* To copy the secret key, hover the pointer towards the secret key phase and click **Copy**.

To view:

> Credit Balance

`GET` is used to retrieve the balance.

Endpoint to retrieve the balance is: 

`{{baseUrl}}/v1/balance`

Response:

Response returns the standard codes.

Response:

Status: `200` OK

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}


