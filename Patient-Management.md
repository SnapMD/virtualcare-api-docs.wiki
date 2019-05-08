There are many things you can do with patients and the below calls should cover most of what you need to get users into our system and manage them. You'll need to be logged in as a clinician or admin with the correct roles in order to use these calls.

## <a name="userCheck"></a>Checking For Patient by E-Mail Address
Before creating a patient or trying to manipulate a patient, it is very helpful to verify that they aren't already in the system and get their internal patient ID number. Accounts are set up based on a unique e-mail address, which is used for login.

To use this endpoint, make a get request to `v2/admin/patients`. Include the query string value `email` with the e-mail address you are checking. If a patient is found, their basic profile information is returned. If the patient does not exist, an error message is returned indicating such.

### Example:

The following example shows us checking for a patient account with the e-mail address of `patient@example.com`.

#### Request
**GET** `https://sandbox.connectedcare.md/api/v2/admin/patients?email=patient@example.com`

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response (User Found)
Response Code (Success): 200 OK
```json
{
  "data": {
    "patientId": 3381,
    "firstName": "Example",
    "lastName": "Patient",
    "email": "patient@example.com",
    "dob": "1981-12-10T01:01:01Z",
    "address": "121 W Lexington Dr, Glendale, CA 91203",
    "addressObject": {
         "line1": "121 W Lexington Drive",
         "line2": "Suite 412",
         "city": "Glendale",
         "state": "CA",
         "stateCode": "CA",
         "postalCode": "91203",
         "countryCode": "US",
         "country": "US",
         "addressText": "121 W Lexington Dr, Glendale, CA 91203"
      },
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

## <a name="userProfile"></a>Getting Patient Profile Information
You can check the data the Virtual Consultation Management system has about a patient once you know their internal patient ID. Information includes basic and full profile, medical history, and other related data.

To use this endpoint, make a get request to `v2/patients/profile/PATIENT_ID`, where "PATIENT_ID" is the internal ID number of the patient in the VCM platform. Include the query string value `include` with one of the following words, which indicate the profile detail you want to see: "AccountDetails, Physician, Pharmacy, Anatomy, Addresses, Consultations, Tracking, All". If a patient with the ID exists in your account, the requested information is returned. If the patient does not exist, a 404 error will be returned.

### Example:

The following example shows us requesting address info for the patient with ID 3381.

#### Request
**GET** `https://sandbox.connectedcare.md/api/v2/patients/profile/3381?include=addresses`

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response (User Found)
Response Code (Success): 200 OK
```json
{
  "data": [
    {
      "_dob": "1981-04-28T00:00:00Z",
      "address": "121 W Lexington Dr, Glendale, CA 91203",
      "addressObject": {
         "line1": "121 W Lexington Drive",
         "line2": "Suite 412",
         "city": "Glendale",
         "state": "CA",
         "stateCode": "CA",
         "postalCode": "91203",
         "countryCode": "US",
         "country": "US",
         "addressText": "121 W Lexington Dr, Glendale, CA 91203"
      },
      "addresses": [
        {
          "addressText": "121 W Lexington Dr, Glendale, CA 91203",
          "isActive": true
        }
      ],
      "country": "1",
      "countryCode": "+1",
      "createDate": "0001-01-01T00:00:00Z",
      "dob": "4/28/1981",
      "gender": "M",
      "homePhone": "",
      "lastName": "TestPatient",
      "mobilePhone": "+1-555-555-1234",
      "patientName": "John",
      "schoolContact": "",
      "schoolName": "",
      "personId": "3fbcfe23-7f18-4222-809a-2a9af209c118"
    }
  ],
  "total": 1
}
```

## <a name="userCreate"></a>Creating a Patient
For a patient to have a consultation on the VCM system, they must have an account on it. If you have confirmed that the patient isn't in our system, you can create an account for them with the following call.

To create a user, you will need to post a JSON request to `/api/v2/admin/patients` with the following parameters:

* firstName - (string) The patient's first name
* lastName - (string) The patient's last (family) name
* email - (string) The e-mail address for the user. This will be their login
* dob - (string) An [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date representing the patient's date of birth
* address - null - deprecated
* addressObject - (object) The complete address of the patient
    * line1 - (string) Line 1 of the patient address
    * line2 - (string) Line 2 of the patient address
    * city - (string) City of the patient address
    * state & stateCode - (string) State code of the patient address, can be blank for non US addresses
    * country & countryCode - (string) ISO Country code of the patient address, view codes [here](http://www.nationsonline.org/oneworld/country_code_list.htm)
* countryId - (integer) The ID of the country where the user resides. You can find a list of country IDs with the [Utility-Calls#getCountry](Get Country) API call
* timeZoneId - (integer) The ID of the timezone for the user. You can find a list of timezones with the [Utility-Calls#getTz](Get Timezone) API call
* mobileNumberWithCountryCode - (string) The user's mobile number (used for SMS appointment reminders)
* gender - (character) Either M for male or F for female
* preventSendingInvitation - (boolean) Optional. Set to "true" if you want to suppress the patient getting an account creation e-mail from the VCM system. Useful for account creation for SSO purposes. Defaults to "false".
* status - (integer) Optional. Set to "1" if you want the user activated immediately. This makes the most sense if you set `preventSendingInvitation` to true. Defaults to "-1" which means the user account is not active.
* createUserWithoutEmail - (bool) The user can be created without email.  Set to true if you want to create user without email address (login).

You will get back a JSON response with a success message and the user's patient ID if the creation was a success.

Note that you must provide a bearer authentication token for a user that has permission to create users.

### Example:

The following example shows the creation of a patient and a successful response.

#### Request
**POST** `https://sandbox.connectedcare.md/api/v2/admin/patients`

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
  "address": null,
  "addressObject": {
         "line1": "121 W Lexington Drive",
         "line2": "Suite 412",
         "city": "Glendale",
         "state": "CA",
         "stateCode": "CA",
         "postalCode": "91203",
         "countryCode": "US",
         "country": "US"
      },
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

## <a name="userDelete"></a>Deactivating (Deleting) A Patient
If you need to remove a patient's access to the VCM system, it's very easy to deactivate their account. Note that you will not remove any data from the system, but rather just render their account inactive. This preserves data that may be required in the future and allows you to re-activate a user should it be needed.

To use this endpoint, make a delete request to `v2/admin/patients/ID` where ID is the patient ID for the user. You can find the patient ID by requesting the [details](#userDetails) for the patient's e-mail address.

If the call is successful, a 204 status code will be returned with no response body. If the ID passed does not exist in the system, a 404 will be returned.

### Example:

The following example shows us deactivating a patient with the ID 3338.

#### Request
**DELETE** `https://sandbox.connectedcare.md/api/v2/admin/patients/3338`

Headers Sent:
* X-Developer-Id: ****
* Authorization: Bearer ****
* X-Api-Key: ****

#### Response
Response Code (Success): 204 No Content

No content is returned from this call, just the status code.

## <a name="patientStatusUpdate"></a>Activate / Deactivate Patients
**PUT** `v2/clinicians/patients` can be used to update the status of patients.  
The payload is a JSON of an array (data) of patient info:
* patientId: int
* userId: int (userId of the adult patient; if userId is not null, dependents will be activated / deactivated along with the adult patient)
* status: int (1 activate, 0 deactivate)

### Example:

The following example shows us activating a patient user patientId 1234, userId 1001 and deactivating a patient with the patientId 2345.

#### Request
**PUT** `https://sandbox.connectedcare.md/api/v2/clinicians/patients`

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****
* Authorization: Bearer ****

Request Body:
```json
{
  "data": [
    {
      "patientId": 1234,
      "userId": 1001,
      "status": 1
    },
    {
      "patientId": 2345,
      "status": 0
    }
  ]
}
```

#### Response
Response Code (Success): 204 No Content

No content is returned from this call, just the status code.

