<strong>Endpoint: v3/admin/appointments</strong><br />
<br />
<strong>Method: GET</strong><br />
Get a list appointments for the&nbsp;<br />
<br />
<strong>Request</strong>
<table border="1" cellpadding="1" cellspacing="1">
	<caption>Headers</caption>
	<tbody>
		<tr>
			<td><strong>X-Developer-Id</strong></td>
			<td><em>developer id</em></td>
		</tr>
		<tr>
			<td><strong>X-Api-Key</strong></td>
			<td><em>api key</em></td>
		</tr>
		<tr>
			<td><strong>Authorization</strong></td>
			<td>Bearer {{access_token}}</td>
		</tr>
	</tbody>
</table>
&nbsp;

<table border="1" cellpadding="1" cellspacing="1">
	<caption>Parameters (QueryString)</caption>
	<tbody>
		<tr>
			<td>startDate</td>
			<td>datetime</td>
			<td><em>default NOW</em></td>
		</tr>
		<tr>
			<td>endDate</td>
			<td>datetime</td>
			<td><em>default startDate + 30 days</em></td>
		</tr>
		<tr>
			<td>appointmentStatusCodes</td>
			<td>int (array)</td>
			<td><em>0 or more, see&nbsp;<a href="https://app.assembla.com/spaces/snap-md/wiki/Appointment_Encounter_Enums">Appointment Enums</a>&nbsp;for definition</em></td>
		</tr>
		<tr>
			<td>appointmentTypeCodes</td>
			<td>int (array)</td>
			<td><em>0 or more, see&nbsp;<a href="https://app.assembla.com/spaces/snap-md/wiki/Appointment_Encounter_Enums">Appointment Enums</a>&nbsp;for definition</em></td>
		</tr>
		<tr>
			<td>encounterTypeCodes</td>
			<td>int (array)</td>
			<td><em>0 or more, see&nbsp;<a href="https://app.assembla.com/spaces/snap-md/wiki/Appointment_Encounter_Enums">Encounter Enums</a>&nbsp;for definition</em></td>
		</tr>
		<tr>
			<td>take</td>
			<td>int</td>
			<td><em>max rows to return, default 20</em></td>
		</tr>
		<tr>
			<td>skip</td>
			<td>int</td>
			<td><em>pagination starts, default 0</em></td>
		</tr>
	</tbody>
</table>

**sample response**:
```
[
    {
        "appointmentId": "e71709e2-af49-4bd0-9aa0-0cdae41144b3",
        "patientId": 2196,
        "clinicianId": 2228,
        "appointmentStatusCode": "Fulfilled",
        "participants": [
            {
                "participantId": "7a716ef4-0a8c-404a-8380-ae9e908b3c98",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            },
            {
                "participantId": "ec7fd19b-bb96-4e0d-9490-d1f377c1f78b",
                "person": {
                    "id": "1a0135a6-75cf-4a26-a9b1-5c2f4ef65dad",
                    "name": {
                        "given": "Dan",
                        "family": "Kir"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 2,
                    "phones": [
                        {
                            "id": "7c035c1b-81f1-4996-820e-450ad034a92b",
                            "use": "home",
                            "value": "+1123123123"
                        },
                        {
                            "id": "c81d07c2-de9b-4ca6-94bf-b32de9b0ce7e",
                            "use": "mobile",
                            "value": "+1123123123"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "1a0135a6-75cf-4a26-a9b1-5c2f4ef65dad",
                "participantTypeCode": 2
            }
        ],
        "consultationId": 16590,
        "dismissed": false,
        "serviceTypeName": "Self-Scheduling",
        "availabilityBlockId": "4800081c-6f1a-43be-9921-84a950b0694f",
        "waiveFee": false,
        "startTime": "2018-11-26T08:27:00-09:00",
        "endTime": "2018-11-26T08:30:00-09:00",
        "appointmentTypeCode": 3,
        "intakeMetadata": {
            "concerns": [
                {
                    "customCode": {
                        "code": 2306,
                        "description": "Cough"
                    },
                    "isPrimary": true
                }
            ],
            "additionalNotes": ""
        },
        "encounterTypeCode": 3,
        "where": "+111231231212",
        "whereUse": "1",
        "serviceTypeId": 296
    },
    {
        "appointmentId": "58d1f2a7-a32b-46ec-b616-a56b018b0b74",
        "patientId": 2196,
        "clinicianId": 2228,
        "appointmentStatusCode": "Fulfilled",
        "participants": [
            {
                "participantId": "e49d05ec-b5af-40bf-88b9-bcec2bed9886",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            },
            {
                "participantId": "918c2838-a627-47fd-916f-84f99064b71a",
                "person": {
                    "id": "1a0135a6-75cf-4a26-a9b1-5c2f4ef65dad",
                    "name": {
                        "given": "Dan",
                        "family": "Kir"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 2,
                    "phones": [
                        {
                            "id": "7c035c1b-81f1-4996-820e-450ad034a92b",
                            "use": "home",
                            "value": "+1123123123"
                        },
                        {
                            "id": "c81d07c2-de9b-4ca6-94bf-b32de9b0ce7e",
                            "use": "mobile",
                            "value": "+1123123123"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "1a0135a6-75cf-4a26-a9b1-5c2f4ef65dad",
                "participantTypeCode": 2
            }
        ],
        "consultationId": 16589,
        "dismissed": false,
        "serviceTypeName": "Self-Scheduling",
        "availabilityBlockId": "4800081c-6f1a-43be-9921-84a950b0694f",
        "waiveFee": false,
        "startTime": "2018-11-26T08:12:00-09:00",
        "endTime": "2018-11-26T08:15:00-09:00",
        "appointmentTypeCode": 3,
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
        "where": "+111231231212",
        "whereUse": "1",
        "serviceTypeId": 296
    },
    {
        "appointmentId": "90a56dbb-9bab-4e47-bcc4-3fd25a60bd21",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "bb8f3e05-de8b-4688-b1e4-54b2d37ccd20",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16577,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-23T05:16:30.707-09:00",
        "endTime": "2018-11-23T05:31:30.707-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "622ed71f-fe8b-402e-b27d-5fed5a83170a",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "c0fc7788-7618-44d0-9d46-9e8111e445e9",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16576,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-23T04:59:06.937-09:00",
        "endTime": "2018-11-23T05:14:06.937-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "d33a86a1-76b9-466c-a85f-11bd1e53b8af",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "dbae1555-c1b6-4984-b29b-601c3a60e077",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16575,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-23T04:37:06.443-09:00",
        "endTime": "2018-11-23T04:52:06.443-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "7c70cc55-3236-47c4-ba07-795902e1cc27",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "33d6188e-b973-43e2-b78a-576c2dab7c98",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16574,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-23T04:28:20.397-09:00",
        "endTime": "2018-11-23T04:43:20.397-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "68286300-6d54-438c-96d9-8acedef35e83",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "008d0586-3186-4893-b3c3-4d7d6772eb56",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16573,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-23T04:16:56.797-09:00",
        "endTime": "2018-11-23T04:31:56.797-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "bce88004-e8c6-45a3-a351-eed2489d838d",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "88159949-55a5-4a65-ae0c-48ecdf794154",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16570,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-22T06:47:32.913-09:00",
        "endTime": "2018-11-22T07:02:32.913-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    },
    {
        "appointmentId": "6367f4af-747b-4167-8add-8cae39f79916",
        "patientId": 2196,
        "appointmentStatusCode": "Scheduled",
        "participants": [
            {
                "participantId": "f03ec931-4e31-4e88-8c8b-0a4d582224f9",
                "person": {
                    "id": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                    "name": {
                        "given": "Dan",
                        "prefix": "",
                        "suffix": "",
                        "family": "Kir Patient"
                    },
                    "providerId": 126,
                    "statusCode": 1,
                    "contactTypeCode": 1,
                    "phones": [
                        {
                            "id": "bea8a5e0-45b4-4827-a66f-07cba121e68e",
                            "use": "home",
                            "value": "12345"
                        },
                        {
                            "id": "5e94d32b-2200-4c56-bf66-9c1e52099b97",
                            "use": "mobile",
                            "value": "+111231231212"
                        }
                    ]
                },
                "status": 1,
                "attendenceCode": 1,
                "personId": "62be1e84-4c3a-4765-b916-b59fbec058e5",
                "participantTypeCode": 1
            }
        ],
        "consultationId": 16569,
        "dismissed": false,
        "serviceTypeName": "On-Demand",
        "waiveFee": false,
        "startTime": "2018-11-22T06:40:17.49-09:00",
        "endTime": "2018-11-22T06:55:17.49-09:00",
        "appointmentTypeCode": 2,
        "intakeMetadata": {},
        "encounterTypeCode": 1,
        "serviceTypeId": 295
    }
]
```