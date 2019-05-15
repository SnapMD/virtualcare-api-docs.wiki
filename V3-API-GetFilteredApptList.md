## Get Filtered Appointment List

`GET v3/admin/appointments`

`GET v3/patients/appointments`

Returns a list of all appointments satisfying a filter.

Both URLs are equivalent, except `v3/admin/appointments` is intended for use by hospital staff, while `v3/patients/appointments` is intended for patients.

### Permissions

Hospital staff should have one of the following role functions:

* Manage_Staff_Appointments
* View_Staff_Appointments
* Manage_Own_Appointments
* View_Own_Appointments
* Patient_Proxy

`Manage_Own_Appointments` and `View_Own_Appointments` allow to view only own appolntments. 

Patients are allowed to view only their own appointments and appointments of their authorized dependents.

### Query string parameters

<table>
<tr><th>name</th><th>type</th><th>description</th><th>value</th></tr>
<tr><td>startDate</td><td rowspan="2">DateTime?</td><td rowspan="2">Range for appointment start time (in current user time zone).</td><td>Default - now.</td></tr>
<tr><td>endDate</td><td>Default start + 30 days.</td></tr>
<tr><td>appointmentStatusCodes</td><td>int[]</td><td>List of appointment status codes.</td><td>See <a href="Appointment_Encounter_Enums">enum values.</a> Default - all.</td></tr>
<tr><td>appointmentTypeCodes</td><td>int[]</td><td>List of appointment type codes.</td><td>See <a href="Appointment_Encounter_Enums">enum values.</a> Default - all.</td></tr>
<tr><td>encounterTypeCodes</td><td>int[]</td><td>List of encounter type codes.</td><td>See <a href="Appointment_Encounter_Enums">enum values.</a> Default - all.</td></tr>
<tr><td>clinicianIds</td><td>int[]</td><td>List of clinician <code>userId</code>s. Only appointments for those clinicians are returned.</td><td>Default - all.</td></tr>
<tr><td>patientIds</td><td>int[]</td><td>List of patients <code>patientId</code>s. Only appointments for those patients are returned.</td><td>Default - all.</td></tr>
<tr><td>includePatientDependents</td><td>bool</td><td>Do include patient dependents in addition to <code>patientIds</code>?</td><td>Default - false.</td>
<tr><td>patientOrPhysicianNameFilter</td><td>string</td><td>This string should match part of the patient of clinician full name.</td><td>Default - not use.</td>
<tr><td>sortOrderFields</td><td>SortOrderField[]</td><td>List of fileds used to order result set.</td><td>Field name may be one of the 'date' (sort by start time), 'patient' (sort by patient full name) or 'provider' (clinician full name). Default - no specific sort.</td>
<tr><td>skip</td><td rowspan="2">int</td><td rowspan="2">How many result records to skip/return for pagination.</td><td>Default 0.</td></tr>
<tr><td>take</td><td>Default 20.</td></tr>
</table>

### Result

Result is a list of appointments (of type `AppointmentResponse[]`) satisfying the filter.
List may be empty. 

### Sample request

    GET /api/v3/admin/appointments?startDate=2019-01-15&sortOrderFields[0][name]=date&sortOrderFields[0][direction]=Descending&includePatientDependents=true

### Sample response

    [
        {
            "appointmentId": "e10298a1-4115-479b-addf-ed606714b1cc",
            "patientId": 514,
            "clinicianId": 6653,
            "appointmentStatusCode": "Scheduled",
            "participants": [
                {
                    "participantId": "57437f43-2607-404d-8fc4-0e1501a1b3c6",
                    "person": {
                        "id": "f1557983-ca8f-445e-a1c1-8aca6199e35e",
                        "name": {
                            "given": "dejan321zivanovic",
                            "prefix": "",
                            "suffix": ""
                        },
                        "providerId": 126,
                        "statusCode": 1,
                        "contactTypeCode": 1,
                        "phones": []
                    },
                    "status": 1,
                    "attendenceCode": 1,
                    "personId": "f1557983-ca8f-445e-a1c1-8aca6199e35e",
                    "participantTypeCode": 1
                },
                {
                    "participantId": "a2c70bdc-de4c-4e68-a364-9c64ba5d9570",
                    "person": {
                        "id": "53484dcc-83ea-4e9f-8af7-c93bbeb1445d",
                        "name": {
                            "given": "Bob",
                            "family": "Ivonoff"
                        },
                        "providerId": 126,
                        "statusCode": 1,
                        "contactTypeCode": 2,
                        "phones": [
                            {
                                "id": "e000fcbd-7668-48fe-b30c-695ed504de6b",
                                "use": "home",
                                "value": "+37511111"
                            },
                            {
                                "id": "ecc29805-0bd0-4e15-9aaa-f03b004e176f",
                                "use": "mobile",
                                "value": "+38011111"
                            }
                        ]
                    },
                    "status": 1,
                    "attendenceCode": 1,
                    "personId": "53484dcc-83ea-4e9f-8af7-c93bbeb1445d",
                    "participantTypeCode": 2
                }
            ],
            "dismissed": false,
            "serviceTypeName": "qa test",
            "availabilityBlockId": "063f7c99-8432-47f6-81b2-620520b8db15",
            "waiveFee": true,
            "startTime": "2019-02-13T19:00:00+03:00",
            "endTime": "2019-02-13T19:02:00+03:00",
            "appointmentTypeCode": 1,
            "intakeMetadata": {
                "concerns": [
                    {
                        "customCode": {
                            "code": 2305,
                            "description": "Fever (100+)"
                        },
                        "isPrimary": true
                    }
                ],
                "additionalNotes": ""
            },
            "encounterTypeCode": 3,
            "paymentRequisites": {
                "consultationAmount": 5
            },
            "where": "",
            "whereUse": "1",
            "serviceTypeId": 1823,
            "zonedTime": {
                "timeZoneId": 20,
                "startTime": "2019-02-13T19:00:00Z",
                "endTime": "2019-02-13T19:02:00Z"
            }
        },
    .....
        {
            "appointmentId": "0affb314-7684-40a7-9caa-118cd6518ff9",
            "patientId": 25937,
            "clinicianId": 6653,
            "appointmentStatusCode": "Scheduled",
            "participants": [
    .....
            "paymentRequisites": {
                "cimProfileId": "15886118",
                "consultationAmount": 7
            },
            "where": "+111111",
            "whereUse": "1",
            "serviceTypeId": 307
        }
    ]