The following block is a sample for **Call Patient Profile**. For further details, please see annotated sample that follows this block.

* **Call Patient Profile Sample**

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
      "address": "7292 Dictum Ave, San Antonio MI 47096",
      "addressLocation": {
        "addressText": "7292 Dictum Ave, San Antonio MI 47096",
        "country": "United States",
        "countryCode": "US",
        "state": "Michigan",
        "stateCode": "MI",
        "zip": "47096",
        "city": "San Antonio"
      },
      "addresses": [
        {
          "addressText": "7292 Dictum Ave, San Antonio MI 47096",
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
        "heightUnit": "ft|in",
        "heightUnitId": 3615,
        "weight": "123",
        "weightUnit": "lbs",
        "weightUnitId": 3613
      },
      "countryCode": "+1",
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
      "mobilePhone": "+014445556667",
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

Annotated Sample Follows:
![Patient Profile Sample Annotated.jpeg](Patient-Profile-Sample-Annotated.jpeg)
