`because update patient profile API will replace the existing values with the provided values in the PUT payload, it is important to get the existing values before performing an update.`
* Call Patient Profile Get API
```
GET v2/patients/profile/:patientId?include=all&role=4
```
&nbsp;&nbsp;&nbsp;headers: 
```
X-Api-Key:your_api_key 
X-Developer-Id:your_developer_id 
Authorization:Bearer token_from_token_api
```
&nbsp;&nbsp;&nbsp;sample response:
```
{
  "data": [
    {
      "identifiers": [
        {
          "identifierTypeCode": "AN",
          "identifierTypeTitle": "Account number",
          "value": "1234567890",
          "effectiveDate": "2017-05-25T00:14:41.077Z",
          "statusCode": 1,
          "readOnly": false
        },
        {
          "identifierTypeCode": "MA",
          "identifierTypeTitle": "Patient Medicaid number",
          "value": "23456789",
          "effectiveDate": "2017-05-25T00:22:38.643Z",
          "statusCode": 1,
          "readOnly": false
        }
      ],
      "account": {
        "createDate": "2016-02-29T11:26:36.053Z",
        "email": "jdoe+10001@example.com",
        "hospitalId": 126,
        "isActive": "A",
        "isChild": "N",
        "isDependent": "N",
        "isUserActive": "A",
        "patientId": 3250,
        "profileImage": "/images/default-user.jpg",
        "timeZoneId": 2,
        "updateDate": "2017-05-25T00:23:06.527Z",
        "userRoleDescription": "Account Admin"
      },
      "address": "123 First Ave,\n London E12, UK",
      "addressLocation": {
        "addressText": "123 First Ave, London E12, UK",
        "country": "United Kingdom",
        "countryCode": "GB",
        "state": "England",
        "stateCode": "England",
        "zip": "E12",
        "city": ""
      },
      "addresses": [
        {
          "addressText": "123 First Ave, London E12, UK",
          "isActive": true
        }
      ],
      "anatomy": {
        "bloodType": "O+",
        "bloodTypeId": 2193,
        "ethnicity": "Asian",
        "ethnicityId": 2204,
        "eyeColor": "Green",
        "eyeColorId": 2199,
        "hairColor": "Red",
        "hairColorId": 2234,
        "height": "5|5",
        "heightUnit": "ft/in",
        "heightUnitId": 3615,
        "weight": "123",
        "weightUnit": "lbs",
        "weightUnitId": 3613
      },
      "countryCode": "+44",
      "createDate": "0001-01-01T00:00:00Z",
      "dob": "12/21/1995",
      "fieldChangesTrackingDetails": {
        "address": true,
        "bloodType": true,
        "country": true,
        "currentMedications": true,
        "dob": true,
        "email": true,
        "ethnicity": true,
        "eyeColor": true,
        "hairColor": true,
        "height": true,
        "heightUnit": true,
        "homePhone": true,
        "lastName": true,
        "medicalConditions": true,
        "medicationAllergies": true,
        "mobilePhone": true,
        "patientName": true,
        "pharmacyContact": true,
        "physicianSpecialist": true,
        "physicianSpecialistContact": true,
        "preferedPharmacy": true,
        "primaryPhysician": true,
        "primaryPhysicianContact": true,
        "priorSurgeries": true,
        "timeZone": true,
        "weight": true,
        "weightUnit": true
      },
      "gender": "M",
      "homePhone": "1234567890",
      "lastName": "LastName",
      "medicalHistory": {
        "concerns": [],
        "medicationAllergies": [
          {
            "recordedDate": "2017-05-25T00:23:07.17Z",
            "code": 1000000056,
            "description": "Amphetamines"
          },
          {
            "recordedDate": "2017-05-25T00:23:07.107Z",
            "code": 1000000052,
            "description": "Actos"
          },
          {
            "recordedDate": "2017-05-25T00:23:07.153Z",
            "code": 1000000054,
            "description": "Allergy Medication"
          },
          {
            "recordedDate": "2017-05-25T00:23:07.153Z",
            "code": 1000000053,
            "description": "Adderall"
          }
        ],
        "surgeries": [
          {
            "description": "surgery 1",
            "month": 2,
            "year": 2015
          },
          {
            "description": "surgery 2",
            "month": 4,
            "year": 2016
          },
          {
            "description": "surgery 3",
            "month": 1,
            "year": 2017
          }
        ],
        "medicalConditions": [
          {
            "code": 2211,
            "description": "Allergies"
          },
          {
            "code": 2210,
            "description": "ADD or ADHD"
          },
          {
            "code": 2213,
            "description": "Cancer"
          },
          {
            "code": 2214,
            "description": "Cerebral Palsy"
          }
        ],
        "medications": [
          {
            "code": 2224,
            "description": "Allergy Medications"
          },
          {
            "code": 2225,
            "description": "Antibiotics"
          },
          {
            "code": 2227,
            "description": "Pain Medications"
          },
          {
            "code": 2229,
            "description": "Seizure Medications"
          }
        ]
      },
      "mobilePhone": "+444445556667",
      "patientName": "FirstName",
      "personId": "af862123-2254-454e-b61c-1eae518f8a7c",
      "pharmacyDetails": {
        "preferedPharmacy": "CVS",
        "pharmacyContact": "18005552222"
      },
      "physicianDetails": {
        "primaryPhysician": "Dr. Who",
        "primaryPhysicianContact": "800-555-1212",
        "physicianSpecialist": "Dr. What",
        "physicianSpecialistContact": "8884449999"
      },
      "schoolContact": "",
      "schoolName": ""
    }
  ],
  "total": 1
}
``` 

* Prepare update payload base on existing data
<br/>Then call Patient Profile Update API
```
PUT patients/profile
```
&nbsp;&nbsp;&nbsp;headers: 
```
X-Api-Key:your_api_key 
X-Developer-Id:your_developer_id 
Authorization:Bearer token_from_token_api
```
&nbsp;&nbsp;&nbsp;body:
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