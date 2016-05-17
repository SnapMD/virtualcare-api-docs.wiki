There are many things you can do with patients and the below calls should cover most of what you need to get users into our system and manage them. You'll need to be logged in as a clinician or admin with the correct roles in order to use these calls.

## <a name="userCheck"></a>Checking For Patient by E-Mail Address
Before creating a patient or trying to manipulate a patient, it is very helpful to verify that they aren't already in the system. We identify accounts based on the e-mail address they use for login.

To use this endpoint, make a get request to `v2/admin/patients`. Include the query string value `email` with the e-mail address you are checking. If a patient is found, their basic profile information is returned. If the patient does not exist, an error message is returned indicating such.

### Example:

The following example shows us checking for a patient account with the e-mail address of 'patient@example.com'.

#### Request
**GET** https://sandbox.connectedcare.md/api/v2/admin/patients?email=patient@example.com

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response (User Found)
Response Code (Success): 200 OK
```json
{
  "data": {
    "firstName": "Example",
    "lastName": "Patient",
    "email": "patient@example.com",
    "dob": "1981-12-10T01:01:01Z",
    "address": "121 W Lexington Dr, Glendale, CA 91203",
    "countryId": 1,
    "timeZoneId": 83,
    "mobileNumberWithCountryCode": "+1-555-555-1212",
    "gender": "M"
  },
  "success": true
}
```

#### Response (No Such User)
Response Code (User Not Found): 404 Not Found
```json
"Patient user not found."
```

## <a name="userDetails"></a>User Details
For some calls, like making a patient inactive, you'll need more detail than the basic check call returns. For this situation, you can request full detail for a patient's profile.

To use this endpoint, make a get request to `v2/admin/patients/onboardDetail`. Include the query string value `email` with the e-mail address you are checking. If a patient is found, extended details are returned for the account associated with the e-mail address. If the patient does not exist, an error message is returned indicating such.

Because this call is more resource intensive, it is highly recommended to only use it when you need the extended detail for your use.

### Example:

The following example shows us looking up the details of the patient account for 'patient@example.com'.

*Note:* The response has been shortened from the actual response you will get back for a valid patient.

#### Request
**GET** https://apidocstest.sandbox.connectedcare.md/api/v2/admin/patients/onboardDetail?email=patient@example.com

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response
Response Code (Success): 200 OK
```json
{
  "data": {
    "user": {
      "userId": 25487,
      "email": "patient@example.com",
      "password": "",
      "userTypeId": 1,
      "hospitalId": 131,
    }
  }
}
```


## <a name="userCreate"></a>Creating a Patient
For a patient to have a consultation on the VCM system, they must have an account on it. If you have confirmed that the patient isn't in our system, you can create an account for them with the following call.

To create a user, you will need to post a JSON request to `/api/v2/admin/patients` with the following parameters:

* firstName - (string) The patient's first name
* lastName - (string) The patient's last (family) name
* email - (string) The e-mail address for the user. This will be their login
* dob - (string) An [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date representing the patient's date of birth
* address - (string) The address of the patient
* countryId - (integer) The ID of the country where the user resides. You can find a list of country IDs with the [Utility-Calls#getCountry](Get Country) API call
* timeZoneId - (integer) The ID of the timezone for the user. You can find a list of timezones with the [Utility-Calls#getTz](Get Timezone) API call
* mobileNumberWithCountryCode - (string) The user's mobile number (used for SMS appointment reminders)
* gender - (character) Either M for male or F for female
* preventSendingInvitation - (boolean) Optional. Set to "true" if you want to supress the patient getting an account creation e-mail from the VCM system. Useful for account creation for SSO purposes. Defaults to "false".
* status - (integer) Optional. Set to "1" if you want the user activated immediately. This makes the most sense if you set `preventSendingInvitation` to true. Defaults to "-1" which means the user account is not active.

You will get back a JSON response with a success message and the user's patient ID if the creation was a success.

Note that you must provide a bearer authentication token for a user that has permission to create users.

### Example:

The following example shows the creation of a patient and a successful response.

#### Request
**POST** https://sandbox.connectedcare.md/api/v2/admin/patients

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

Request Body:
Response Code (Success): 200 OK
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "jdoe@example.com",
  "dob": "1981-12-10T10:01:01Z",
  "address": "121 W Lexington Dr, Glendale, CA 91203",
  "countryId": 1,
  "timeZoneId": 83,
  "mobileNumberWithCountryCode": "+1-555-555-4321",
  "gender": "M"
}
```

#### Response
```json
{
  "data": [
    {
      "patientId": 3338
    }
  ],
  "message": "Success"
}
```

## <a name="userDelete"></a>Deactivating A Patient
If you need to remove a patient's access to the VCM system, it's very easy to deactivate their account. Note that you will not remove any data from the system, but rather just render their account inactive. This preserves data that may be required in the future and allows you to re-activate a user should it be needed.

To use this endpoint, make a delete request to `v2/admin/patients/ID` where ID is the patient ID for the user. You can find the patient ID by requesting the [details](#userDetails) for the patient's e-mail address.

If the call is successful, a 204 status code will be returned with no response body. If the ID passed does not exist in the system, a 404 will be returned.

*Note:* Once deactivated, there is currently no way to re-activate a patient via the API directly.

### Example:

The following example shows us deactivating a patient with the ID 3338.

#### Request
**DELETE** https://sandbox.connectedcare.md/api/v2/admin/patients/3338

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response
Response Code (Success): 204 No Content

No content is returned from this call, just the status code.
