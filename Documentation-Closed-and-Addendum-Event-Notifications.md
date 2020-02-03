We have added support for following new event notifications.

- Consultation ended
- Documentation closed (explicitly closed by provider)
- SOAP addendum created
- Medical codes addendum created

Note – If provider did not explicitly close the note (signed) then notification won’t be sent. If 24 hours elapsed since encounter ended/disconnected without explicitly closing the notes, then client should assume the note was closed (signed). In this case API doesn’t notify client.

# Subscribe to Events

- Subscribe events from SnapMDAdmin, and provider secret and callback URL

![](https://static.slab.com/prod/uploads/mxclnads/posts/images/H4jHYBh1tpHsZp_3AK0_gAlA.png)



# Example notification request body

Consultation ended

```
{
   "ConsultationId": 27368,
   "UserEventTypeCode": 2,
   "EventName": "PatientQueueConsultationEnd",
   "EventTime": "2019-12-09T08:27:26.4866347Z",
   "HospitalId": 1,
   "ActingUserId": 16,
   "EventId": "f3067ab2-a51b-40bd-968a-168db4e032c5"
}
```

Documentation closed

```
{
  "ConsultationId": 27368,
  "UserEventTypeCode": 6,
  "EventName": "EncounterDocumentation.Closed",
  "EventTime": "2019-12-09T08:27:26.6575032Z",
  "HospitalId": 1,
  "ActingUserId": 16,
  "EventId": "a8195cdd-21ae-489c-b4bf-55516faa0948"
}
```

Addendum – SOAP created

```
{
	"ConsultationId": 27359,
	"UserEventTypeCode": 6,
	"EventName": "EncounterDocumentation.Addendum.SOAP.Created",
	"EventTime": "2019-12-09T08:42:37.5323636Z",
	"HospitalId": 1,
	"ActingUserId": 16,
	"EventId": "619feea0-808e-4168-be7e-dd4746a2f882"
}
```

Addendum – Medical code created

```
{
	"ConsultationId": 27359,
	"UserEventTypeCode": 6,
	"EventName": "EncounterDocumentation.Addendum.MedicalCodes.Created",
	"EventTime": "2019-12-09T08:44:29.3859947Z",
	"HospitalId": 1,
	"ActingUserId": 16,
	"EventId": "c52e1c4a-2629-41cf-b2c3-dd32ca4ccc2b"
}
```

# Testing with ngrok and snapwebhook application

- Download example client application from - [https://drive.google.com/open?id=1UgmzdToh5k2LQUNah1LAVi74SelSwjXs](https://drive.google.com/open?id=1UgmzdToh5k2LQUNah1LAVi74SelSwjXs)
- Go to snap-webhooks folder and run `>npm install`
- Run the application `>node app.js`
- Download and install ngrok from - [https://ngrok.com/](https://ngrok.com/)
- Run ngrok `cmd>ngrok.exe http 8088`_’_

You can see event notifications in ngrok inspector - [http://127.0.0.1:4040/inspect/http](http://127.0.0.1:4040/inspect/http) and webhook application. Once event notification is received, the client can call - ``${baseUrl}/api/v3/admin/consultations/${consultationId}`?ops=soapnote,medcodes` to consultation details including SOAP and medical codes

Example response of ``${baseUrl}/api/v3/admin/consultations/${consultationId}`?ops=soapnote,medcodes`

```
{
  "consultationId": 27359,
  "hospitalId": 1,
  "patient": {
    "userId": 794,
    "patientId": 556,
    "firstName": "d31",
    "lastName": "d31",
    "gender": "M",
    "dob": "1912-12-12T00:00:00Z",
    "person": {
      "id": "adbd82ba-8959-4cca-947a-0a562cdd00f1",
      "name": {
        "given": "d31",
        "prefix": "",
        "suffix": "",
        "family": "d31"
      },
      "providerId": 1,
      "statusCode": 1,
      "contactTypeCode": 1,
      "phones": [
        {
          "id": "e8eccbd5-b88f-4a12-9481-f8e666d081c8",
          "use": "mobile",
          "value": "+11)44444444"
        }
      ]
    },
    "patientAddress": {
      "line1": "17801 International Blvd",
      "line2": "",
      "city": "Seattle",
      "state": "WA",
      "stateCode": "WA",
      "postalCode": "98158",
      "country": "US",
      "countryCode": "US",
      "addressText": "17801 International Blvd, Seattle, WA 98158, US"
    }
  },
  "provider": {
    "userId": 10810,
    "firstName": "doc32",
    "lastName": "doc32",
    "gender": "M",
    "person": {
      "id": "65ab1f67-e26c-46c4-9050-708a5754d77d",
      "name": {
        "given": "doc32",
        "family": "doc32"
      },
      "photoUrl": "https://snap.local/api/v2.1/images/a6780ce1-7791-4d2a-a41e-30238ad9ce3c",
      "profileImageId": "a6780ce1-7791-4d2a-a41e-30238ad9ce3c",
      "providerId": 1,
      "statusCode": 1,
      "contactTypeCode": 2,
      "phones": []
    }
  },
  "encounterTypeCode": 3,
  "consultationStatus": 72,
  "consultationTime": "2019-12-02T04:41:44.067-06:00",
  "consultationDuration": 111,
  "isScheduled": false,
  "isNoCharge": false,
  "isHealthPlanApply": false,
  "consultationAmount": 121.0,
  "soapNote": {
    "subjective": "s1",
    "objective": "o1",
    "assessment": "a1",
    "plan": "p1"
  },
  "encounterNotes": [
    {
      "codeId": 107,
      "codeName": "Subjective",
      "description": "s1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.357Z"
    },
    {
      "codeId": 108,
      "codeName": "Objective",
      "description": "o1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.363Z"
    },
    {
      "codeId": 109,
      "codeName": "Assessment",
      "description": "a1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.363Z"
    },
    {
      "codeId": 110,
      "codeName": "Plan",
      "description": "p1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.367Z"
    }
  ],
  "encounterNoteAddendums": [
    {
      "codeId": 107,
      "codeName": "Subjective",
      "description": "as1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:54:37.117Z"
    },
    {
      "codeId": 108,
      "codeName": "Objective",
      "description": "ao1",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:54:37.117Z"
    },
    {
      "codeId": 110,
      "codeName": "Plan",
      "description": "Adding plan",
      "providerId": 16,
      "providerFirstName": "Christie",
      "providerLastName": "Threlkeld2",
      "createdDate": "2019-12-09T08:42:37.527Z"
    }
  ],
  "medicalCodeDetails": [
    {
      "shortDescription": "00100-Anesthesia for procedure on salivary gland with biopsy",
      "medicalCodingSystem": "CPT",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.3Z"
    },
    {
      "shortDescription": "00102-Anesthesia for procedure to repair lip defect present at birth",
      "medicalCodingSystem": "CPT",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.307Z"
    },
    {
      "shortDescription": "AB1.02-Typhoid fever with heart involvement",
      "medicalCodingSystem": "ICD-10-DX",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.307Z"
    },
    {
      "shortDescription": "AB0-Cholera",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:43:37.307Z"
    }
  ],
    {
      "shortDescription": "00120-Anesthesia for biopsy of external middle and inner ear",
      "medicalCodingSystem": "CPT",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:54:37.16Z"
    },
    {
      "shortDescription": "AB0.1-Cholera due to Vibrio cholerae 01, biovar eltor",
      "medicalCodingSystem": "ICD-10-DX",
      "providerId": 10810,
      "providerFirstName": "doc32",
      "providerLastName": "doc32",
      "createdDate": "2019-12-02T10:54:37.16Z"
    },
    {
      "shortDescription": "00144-Anesthesia for procedure on eye for corneal transplant",
      "medicalCodingSystem": "CPT",
      "providerId": 16,
      "providerFirstName": "Christie",
      "providerLastName": "Threlkeld2",
      "createdDate": "2019-12-09T08:44:29.377Z"
    }
  ]
}
```