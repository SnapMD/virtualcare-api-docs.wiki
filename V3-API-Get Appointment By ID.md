## Get Appointment By ID

`GET v3/admin/appointments/{appointmentId:guid}`

`GET v3/patients/appointments/{appointmentId:guid}`

Returns an appointment by appointmentId.

Both URLs are equivalent, except `v3/admin/appointments/{appointmentId:guid}` is intended for use by hospital staff, while `v3/patients/appointments/{appointmentId:guid}` is intended for patients.

### Permissions

Hospital staff should have one of the following role functions:

* Manage_Staff_Appointments
* View_Staff_Appointments
* Manage_Own_Appointments
* View_Own_Appointments
* Patient_Proxy

`Manage_Own_Appointments` and `View_Own_Appointments` allow to view only own appolntments. Anyway, only appointments from user's hospital are visible.

Patients are allowed to view only their own appointments and appointments of their authorized dependents.

### Result

Result is an appointment with given id or error code 400 with detailed message in the body.

### Sample request

    GET /api/v3/admin/appointments/2fea8e2d-43af-4469-bdcf-e269891bc54f

### Sample response (success)

    Status: 200 OK

    {
        "appointmentId": "2fea8e2d-43af-4469-bdcf-e269891bc54f",
        "patientId": 23212,
        "clinicianId": 5925,
        "appointmentStatusCode": "Fulfilled",
        "participants": [
            {
                "participantId": "fa164247-c18b-42ba-998f-67952d5ca9da",
                "person": {
                    "id": "7c011cc3-ef7f-4a68-be33-e1b65ad4f63f",
                    "name": {
                        "given": "1",
                        "prefix": "",
                        "suffix": "",
                        "family": "s.d.patient"
                    },
                    "photoUrl": "https://snap.local/api/v2.1/images/    7a872097-c620-4391-af62-416f4aa08c60",
                    "profileImageId": "7a872097-c620-4391-af62-416f4aa08c60",
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "f326d803-596a-46a3-8097-20ce70cda1b8",
                            "use": "mobile",
                            "value": "+111111"
                        },
                        {
                            "id": "f7708034-ddb4-401b-9044-68b23c45aae5",
                            "use": "home",
                            "value": "11111"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "7c011cc3-ef7f-4a68-be33-e1b65ad4f63f",
                "participantTypeCode": 1
            },
            {
                "participantId": "61bfaaae-4337-4519-94ef-7c55783c8991",
                "person": {
                    "id": "7fc13f97-a4bc-4619-bcf2-d00ac51778c5",
                    "name": {
                        "given": "Serge",
                        "family": "Dyomin"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 2,
                    "phones": [
                        {
                            "id": "fc63b58a-b507-420d-8dbf-5a8ed1da5543",
                            "use": "mobile",
                            "value": "+71234567"
                        },
                        {
                            "id": "5b4df508-7379-4e0b-85a4-f891d4f9eae1",
                            "use": "home",
                            "value": "+71234567"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "7fc13f97-a4bc-4619-bcf2-d00ac51778c5",
                "participantTypeCode": 2
            }
        ],
        "consultationId": 41579,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "availabilityBlockId": "a4dc292d-85fd-48cb-87f4-5ab42566f1b7",
        "waiveFee": false,
        "startTime": "2019-01-15T11:00:33.533+03:00",
        "endTime": "2019-01-15T11:06:33.533+03:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 3,
        "serviceTypeId": 306
    }

### Sample response (not found)

    Status: 400 Sp Error 1000404 ExError 0

    {
        "responseCode": 1000404,
        "message": "appointment not found",
        "spCallResult": {
            "DbName": "ConnectedCareTest",
            "Result": "[]",
            "Duration": 6.505,
            "ErrorCode": 1000404,
            "Error": "appointment not found",
            "ExErrorCode": 0,
            "ExError": ""
        }
    }

### Sample response (not authorized)

    Status: 401 Only patients are authorized to use this API

