The following calls are important to the usage of the API and are either required by other calls or do not fit into another category.

## <a name="authToken"></a>Authorization Tokens
To manipulate data via the API, you need to provide a valid authorization token. The use of the token follows [OAuth 2.0 Bearer Token](https://tools.ietf.org/html/rfc6750) conventions.

This API call will log in a specified user and return an access token that should then be provided in the API call headers. The token is normally valid for a 24 hour period from generation, but your code should not depend on this exact timing. You should not store this token in any kind of persistent storage on your side, as it acts as username and password for any calls and is sensitive data.

To gain a token, you will need to post a JSON request to `/api/v2/account/token` with the following parameters:

* userTypeId - (integer) 1 for patient, 2 for clinician or admin
* hospitalId - (integer) the numeric ID of the hospital where the account exists
* email - (string) The login e-mail address for the user
* password - (string) The user's password

You will get back a JSON response with an "access_token" value that holds the bearer token you need to present on other calls.

### Example:

The following example shows a login of a clinician to hospital #131 and the response back from the server with the authentication token.

#### Request
**POST** https://sandbox.connectedcare.md/api/v2/account/token

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****

Request Body:
```json
{
  "userTypeId": 2,
  "hospitalId": 131,
  "email": "doctor@example.com",
  "password": "TotallySecretPassword"
}
```

#### Response
Response Code (Success): 200 OK
```json
{
   "data": [
    {
      "access_token": "UTaHYiz3OhGO_ykeWdYQStFlKgr..."
    }
  ],
  "total": 1
}
```

## <a name="hello"></a>Hello Test

To test your use of the bearer token works and that the API system is functioning properly, we offer a "hello" endpoint. If you run into any issues when using the API, you can use this to verify your token and API key are valid.

To use this endpoint, make a get request to `/api/hello`. There are no special parameters to use this call, just make sure the correct headers are in place for your request.

### Example:

The following example shows a test of the hello endpoint using a token for the account user@example.com.

#### Request
**GET** https://sandbox.connectedcare.md/api/hello

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****
* Authorization: Bearer ****

#### Response
Response Code (Success): 200 OK
```json
{
  "hello": "user@example.com!"
}
```

## <a name="getTz"></a>Get Timezones

In some calls, we use or require a numeric ID for a timezone. You can match this ID up with the user's timezone by making this request.

To use this endpoint, make a get request to `/api/timezone`. There are no special parameters to use this call, just make sure the correct headers are in place for your request. The response back is an array of objects with the time zone's ID in the VCM system as `id` and a descriptive name of the timezone in English as `name`.

*Note:* You do not need to pass an authentication header to get this list.

### Example:

The following example shows a test of the timezone endpoint.

*Note:* The response has been shortened from the actual response you will get back.

#### Request
**GET** https://sandbox.connectedcare.md/api/timezone

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****

#### Response
Response Code (Success): 200 OK
```json
{
  "data": [
    {
      "id": 1,
      "name": "(GMT) Casablanca"
    },
    {
      "id": 2,
      "name": "(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London"
    }
  ],
  "success": true
}
```

## <a name="getCountry"></a>Get Countries and Country Codes

In some calls, we use or require a numeric ID for a country or need to know the country calling code for a phone number. By making this request, you can get both items.

To use this endpoint, make a get request to `/api/countrycode`. There are no special parameters to use this call, just make sure the correct headers are in place for your request. The response back is an array of objects with the country's ID code in the VCM system as `id`, the calling code as `code`, and the English name as `name`.

*Note:* You do not need to pass an authentication header to get this list.

### Example:

The following example shows a test of the country code endpoint.

*Note:* The response has been shortened from the actual response you will get back.

#### Request
**GET** https://sandbox.connectedcare.md/api/countrycode

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****

#### Response
Response Code (Success): 200 OK
```json
{
  "data": [
    {
      "id": 1,
      "code": "+1",
      "name": "United States"
    }
  ],
  "success": true
}
```
