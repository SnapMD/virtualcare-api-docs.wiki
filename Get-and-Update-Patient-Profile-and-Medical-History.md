## Get and Update Patient Profile & Medical History

Because updating API for a patient profile will replace the existing values with the provided values in the PUT payload, please ensure that the existing values are obtained **prior** to performing an update.

* Call Patient Profile 
```
GET v2/patients/profile/:patientId?include=all&role=4
```
&nbsp;&nbsp;&nbsp;headers: 
```
X-Api-Key:your_api_key 
X-Developer-Id:your_developer_id 
Authorization:Bearer token_from_token_api
```
&nbsp;&nbsp;&nbsp;[Click here for Sample Response and Annotated Sample Response](https://github.com/SnapMD/virtualcare-api-docs/wiki/Call-Patient-Profile_-Sample-Response-and-Annotated-Sample-Response) 

* Prepare updated payload based on existing data
* Call Patient Profile Update API
```
PUT patients/profile
```
headers: 
```
X-Api-Key:your_api_key 
X-Developer-Id:your_developer_id 
Authorization:Bearer token_from_token_api
```
body:
```
{
  "emailAddress": "jdoe+10001@example.com",
  "patientProfileData": {
    "patientId": 3250,
    "patientName": "FirstName",
    "lastName": "LastName",
    "dob": "1995-12-21",
    "bloodType": 2193,
    "eyeColor": 2199,
    "gender": "M",
    "ethnicity": 2204,
    "hairColor": 2234,
    "homePhone": "1234567890",
    "mobilePhone": "+444445556667",
    "schoolName": "",
    "schoolContact": "",
    "primaryPhysician": "Dr. Who",
    "primaryPhysicianContact": "800-555-1212",
    "physicianSpecialist": "Dr. What",
    "physicianSpecialistContact": "8884449999",
    "preferedPharmacy": "CVS",
    "pharmacyContact": "18005552222",
    "address": "123 First Ave,\n London E12, UK",
    "profileImagePath": "/images/default-user.jpg",
    "profileImage": "/images/default-user.jpg",
    "height": "5|5",
    "weight": 123,
    "heightUnit": 3615,
    "weightUnit": 3613,
    "organizationId": null,
    "locationId": null,
    "country": "+44",
    "identifiers": [
      {
        "effectiveDate": "2017-05-25T00:14:41.077Z",
        "identifierTypeCode": "AN",
        "identifierTypeTitle": "",
        "statusCode": 1,
        "value": "1234567890"
      },
      {
        "effectiveDate": "2017-05-25T00:22:38.644Z",
        "identifierTypeCode": "MA",
        "identifierTypeTitle": "",
        "statusCode": 1,
        "value": "23456789"
      }
    ]
  },
  "timeZoneId": 2,
  "patientProfileFieldsTracing": {
    "weight": true,
    "weightUnit": true,
    "height": true,
    "heightUnit": true,
    "patientName": true,
    "lastName": true,
    "email": true,
    "country": true,
    "mobilePhone": true,
    "homePhone": true,
    "timeZone": true,
    "address": true,
    "dob": true,
    "eyeColor": true,
    "ethnicity": true,
    "hairColor": true,
    "bloodType": true,
    "medicalConditions": true,
    "currentMedications": true,
    "priorSurgeries": true,
    "medicationAllergies": true,
    "primaryPhysician": true,
    "primaryPhysicianContact": true,
    "physicianSpecialist": true,
    "physicianSpecialistContact": true,
    "preferedPharmacy": true,
    "pharmacyContact": true
  },
  "patientMedicalHistoryData": {
    "patientId": 3250,
    "medicalCondition1": 2211,
    "medicalCondition2": 2210,
    "medicalCondition3": 2213,
    "medicalCondition4": 2214,
    "allergicMedication1": 1000000052,
    "allergicMedication2": 1000000053,
    "allergicMedication3": 1000000054,
    "allergicMedication4": 1000000056,
    "priorSurgery1": "surgery 1",
    "priorSurgery2": "surgery 2",
    "priorSurgery3": "surgery 3",
    "surgery1Month": "2",
    "surgery2Month": "4",
    "surgery3Month": "1",
    "surgery1Year": 2015,
    "surgery2Year": 2016,
    "surgery3Year": 2017,
    "takingMedication1": 2224,
    "takingMedication2": 2225,
    "takingMedication3": 2227,
    "takingMedication4": 2229
  }
}
```