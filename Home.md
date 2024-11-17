# Welcome to the My API Documentation Samples Portfolio!
# Introduction to Stripe API
This API provides access to the real time details of users' Stripe accounts, including:
* **Balance**: Displays the available and pending balance.
* **Transactions**: Displays history of the past three months transactions.
* **Currency**: Displays the currency used in each transaction.

`The API can be used by developers to collect 'Stripe account' information of users to assist them with their queries. `

# Authentication
To access the Stripe API, developers have to use the 'Secret Key' provided by Stripe. To access the key:
1. Navigate to the Stripe API webpage, ` https://docs.stripe.com/api`.
2. Create an account by 'Signing in' and log in using your credentials.
3. Click the 'New Business' dropdown on the 'Stripe API' page and click 'Open Dashboard'.
4. Type 'API Key' in the 'Search bar' and click 'Enter'.
5. Click 'Developers > API Keys' in the search results.
6. `Click 'Reveal test key' in the 'Secret key' row to access the secret key. `
7. Copy the secret key to use while accessing the API.
Stripe API supports the 'Bearer Token' authentication type. Use the token to authenticate while sending request.

_NOTE: _

_* All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail. _

_* The API returns request responses in JSON format. When an API request returns an error, it is sent in the JSON response as an error key. _

## Functionality supported by the API

### Balance

* **Method**: Only 'GET' operation is possible in the API.

* **Endpoint URL of Request**: `{{baseUrl}}/v1/balance`.

* **Response**: 
The following codes are retrieved in Response of the API:

* 200: OK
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

* 401: Unauthorized
`{
    "error": {
        "message": "You did not provide an API key. You need to provide your API key in the Authorization header, using Bearer auth (e.g. 'Authorization: Bearer YOUR_SECRET_KEY'). See [https://stripe.com/docs/api#authentication](https://docs.stripe.com/api#authentication) for details, or we can help at [ https://support.stripe.com/.](https://support.stripe.com/)",
        "type": "invalid_request_error"
    }
}`

* 400: Bad Request
{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: parameter 1",
        "param": "parameter 1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_l2VmrBXHZw0RqR?t=1731836331",
        "type": "invalid_request_error"[https://dashboard.stripe.com/test/logs/req_l2VmrBXHZw0RqR?t=1731836331](https://dashboard.stripe.com/test/logs/req_l2VmrBXHZw0RqR?t=1731836331)
    }
}[https://stripe.com/docs/error-codes/parameter-unknown](https://docs.stripe.com/error-codes#parameter-unknown)

#### **Response Parameters**

1. Object (required, string): The object for which to retrieve data. Our object is 'balance' in user's Stripe account.
2. Available (required, string): The available balance in the account. It displays the 'amount', 'currency', and 'source type' of the available balance.
3. Pending (required, string): The pending balance in the account. It displays the 'amount', 'currency', and 'source type' of the pending balance.





 

