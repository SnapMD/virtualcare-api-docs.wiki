# Steps to create and update patient and patient profile

# create access token with SnapMD issued credential, which has proper permissions 

### POST v2/account/token
*headers:*
```
X-Api-Key:your_api_key
X-Developer-Id:your_developer_id
```

*body:*
```
{"userTypeId":2,"hospitalId":your_hospital_id,"email":"your_admin@domain.com","password":"your_password"}
```

## get codesets and ids for later calls 

GET countrycode

## get list of country codes for prefixing mobileNumberWithCountryCode when creating a patient

GET v2/codesets?hospitalId=hospital_id&fields=medicalconditions,medications,medicationallergies,eyecolor,haircolor,ethnicity,bloodtype,relationship,heightunit,weightunit

## get codes for fields in patient profile

GET v2/timezones
*for timezoneId field*

## post basic patient info in order to create a patient record

**mobileNumberWithCountryCode must be prefixed with countryCode**

POST v2/admin/patients

*headers:*

```
X-Api-Key:your_api_key
X-Developer-Id:your_developer_id
Authorization:Bearer token_from_token_api
```

*body:*

```
{
"firstName": "John",
"lastName": "Doe",
"email": "jdoe+001@example.com",
"countryId": 1,
"dob": "01/01/1990",
"address": "1234 main street, Los Angeles, CA 90015",
"mobileNumberWithCountryCode": "+1213-555-1212",
"timeZoneId": 83,
"gender": "M",
"status": 1,
"preventSendingInvitation": true
}
```

## update patient profile 

PUT patients/profile headers: X-Api-Key:your_api_key X-Developer-Id:your_developer_id Authorization:Bearer 

*token_from_token_api*

*body:*

patientId is from previous step
some fields such as heightUnit and weightUnit are using codes from step 2

```
{
"emailAddress": "jdoe+001@example.com",
"patientProfileData": {
"patientId": 7413,
"patientName": "John",
"lastName": "Doe",
"dob": "1990-1-1",
"eyeColor": 2199,
"gender": "M",
"ethnicity": 2205,
"hairColor": 2233,
"homePhone": "",
"mobilePhone": "+1213-555-1212",
"address": "1234 main street, Los Angeles, CA 90015",
"height": "5|2",
"weight": 90,
"heightUnit": 3615,
"weightUnit": 3613,
"identifiers": []
},
"timeZoneId": 83,
"patientMedicalHistoryData": {
"patientId": 7413,
"medicalCondition1": 2212,
"takingMedication1": 2225
}
}
```