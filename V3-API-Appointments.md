<h3>Get a list appointments for given parameters.</h3>


# TO BE DELETED
<strong>GET v3/admin/appointments</strong><br />
<br />
<br />
<strong>Request</strong>
<table cellpadding="1" cellspacing="1">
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
		<tr>
			<td>Time-Zone</td>
			<td>optional, timezone of time fields in response.<br />default: login user's timezone</td>
		</tr>
	</tbody>
</table>
&nbsp;

<table cellpadding="1" cellspacing="1">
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
			<td><em>0 or more, see&nbsp;<a href="Appointment-Encounter-Enums">Appointment Enums</a>&nbsp;for definition</em></td>
		</tr>
		<tr>
			<td>appointmentTypeCodes</td>
			<td>int (array)</td>
			<td><em>0 or more, see&nbsp;<a href="Appointment-Encounter-Enums">Appointment Enums</a>&nbsp;for definition</em></td>
		</tr>
		<tr>
			<td>encounterTypeCodes</td>
			<td>int (array)</td>
			<td><em>0 or more, see&nbsp;<a href="Appointment-Encounter-Enums">Encounter Enums</a>&nbsp;for definition</em></td>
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
<br />

<strong>sample request</strong>
<pre>
GET /api/v3/admin/appointments?startDate=11/21/2018, 7:58:23 AM HTTP/1.1
Host: api.dev2.snapvcm.com
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
time-zone:  Alaskan Standard Time
cache-control: no-cache
Postman-Token: 23b19e19-54b9-46e9-9631-f62234cecf9c
</pre>
<br />
<strong>sample response</strong>:
<pre>
[
    {
        &quot;appointmentId&quot;: &quot;bce88004-e8c6-45a3-a351-eed2489d838d&quot;,
        &quot;patientId&quot;: 2196,
        &quot;appointmentStatusCode&quot;: &quot;Scheduled&quot;,
        &quot;participants&quot;: [
            {
                &quot;participantId&quot;: &quot;88159949-55a5-4a65-ae0c-48ecdf794154&quot;,
                &quot;person&quot;: {
                    &quot;id&quot;: &quot;62be1e84-4c3a-4765-b916-b59fbec058e5&quot;,
                    &quot;name&quot;: {
                        &quot;given&quot;: &quot;Dan&quot;,
                        &quot;prefix&quot;: &quot;&quot;,
                        &quot;suffix&quot;: &quot;&quot;,
                        &quot;family&quot;: &quot;Kir Patient&quot;
                    },
                    &quot;providerId&quot;: 126,
                    &quot;statusCode&quot;: 1,
                    &quot;contactTypeCode&quot;: 1,
                    &quot;phones&quot;: [
                        {
                            &quot;id&quot;: &quot;bea8a5e0-45b4-4827-a66f-07cba121e68e&quot;,
                            &quot;use&quot;: &quot;home&quot;,
                            &quot;value&quot;: &quot;12345&quot;
                        },
                        {
                            &quot;id&quot;: &quot;5e94d32b-2200-4c56-bf66-9c1e52099b97&quot;,
                            &quot;use&quot;: &quot;mobile&quot;,
                            &quot;value&quot;: &quot;+111231231212&quot;
                        }
                    ]
                },
                &quot;status&quot;: 1,
                &quot;attendenceCode&quot;: 1,
                &quot;personId&quot;: &quot;62be1e84-4c3a-4765-b916-b59fbec058e5&quot;,
                &quot;participantTypeCode&quot;: 1
            }
        ],
        &quot;consultationId&quot;: 16570,
        &quot;dismissed&quot;: false,
        &quot;serviceTypeName&quot;: &quot;On-Demand&quot;,
        &quot;waiveFee&quot;: false,
        &quot;startTime&quot;: &quot;2018-11-22T06:47:32.913-09:00&quot;,
        &quot;endTime&quot;: &quot;2018-11-22T07:02:32.913-09:00&quot;,
        &quot;appointmentTypeCode&quot;: 2,
        &quot;intakeMetadata&quot;: {},
        &quot;encounterTypeCode&quot;: 1,
        &quot;serviceTypeId&quot;: 295
    },
    {
        &quot;appointmentId&quot;: &quot;6367f4af-747b-4167-8add-8cae39f79916&quot;,
        &quot;patientId&quot;: 2196,
        &quot;appointmentStatusCode&quot;: &quot;Scheduled&quot;,
        &quot;participants&quot;: [
            {
                &quot;participantId&quot;: &quot;f03ec931-4e31-4e88-8c8b-0a4d582224f9&quot;,
                &quot;person&quot;: {
                    &quot;id&quot;: &quot;62be1e84-4c3a-4765-b916-b59fbec058e5&quot;,
                    &quot;name&quot;: {
                        &quot;given&quot;: &quot;Dan&quot;,
                        &quot;prefix&quot;: &quot;&quot;,
                        &quot;suffix&quot;: &quot;&quot;,
                        &quot;family&quot;: &quot;Kir Patient&quot;
                    },
                    &quot;providerId&quot;: 126,
                    &quot;statusCode&quot;: 1,
                    &quot;contactTypeCode&quot;: 1,
                    &quot;phones&quot;: [
                        {
                            &quot;id&quot;: &quot;bea8a5e0-45b4-4827-a66f-07cba121e68e&quot;,
                            &quot;use&quot;: &quot;home&quot;,
                            &quot;value&quot;: &quot;12345&quot;
                        },
                        {
                            &quot;id&quot;: &quot;5e94d32b-2200-4c56-bf66-9c1e52099b97&quot;,
                            &quot;use&quot;: &quot;mobile&quot;,
                            &quot;value&quot;: &quot;+111231231212&quot;
                        }
                    ]
                },
                &quot;status&quot;: 1,
                &quot;attendenceCode&quot;: 1,
                &quot;personId&quot;: &quot;62be1e84-4c3a-4765-b916-b59fbec058e5&quot;,
                &quot;participantTypeCode&quot;: 1
            }
        ],
        &quot;consultationId&quot;: 16569,
        &quot;dismissed&quot;: false,
        &quot;serviceTypeName&quot;: &quot;On-Demand&quot;,
        &quot;waiveFee&quot;: false,
        &quot;startTime&quot;: &quot;2018-11-22T06:40:17.49-09:00&quot;,
        &quot;endTime&quot;: &quot;2018-11-22T06:55:17.49-09:00&quot;,
        &quot;appointmentTypeCode&quot;: 2,
        &quot;intakeMetadata&quot;: {},
        &quot;encounterTypeCode&quot;: 1,
        &quot;serviceTypeId&quot;: 295
    }
]
</pre>
<hr />

<h3>Get an appointment for given appointmentId.</h3>
<br />
<strong>GET v3/admin/appointments/{{appointmentId}}</strong><br />
<br />
<strong>Request</strong>

<table cellpadding="1" cellspacing="1">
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
		<tr>
			<td>Time-Zone</td>
			<td>optional, timezone of time fields in response.<br />default: login user's timezone</td>
		</tr>
	</tbody>
</table>
&nbsp;
<br />
<strong>sample request</strong>
<pre>
GET /api/v3/admin/appointments/773c53e6-aada-4874-8fed-58c0ef76eff8 HTTP/1.1
Host: api.dev2.snapvcm.com
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
time-zone:  Alaskan Standard Time
cache-control: no-cache
Postman-Token: b8c81053-3c40-49c6-bb89-eb209becf77f
</pre>
<br />
<strong>sample response</strong>:
<pre>
{
    "appointmentId": "773c53e6-aada-4874-8fed-58c0ef76eff8",
    "patientId": 25802,
    "clinicianId": 8545,
    "appointmentStatusCode": "Fulfilled",
    "participants": [
        {
            "participantId": "b7ad4059-7571-4edb-ba0b-0765fef483a7",
            "person": {
                "id": "96a399e1-a515-4ae6-a3ec-662078aefff7",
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
                        "id": "d3fe1838-dfa0-482b-a6c2-7993be633e48",
                        "use": "mobile",
                        "value": "+11231231212"
                    }
                ]
            },
            "status": 1,
            "attendenceCode": 1,
            "personId": "96a399e1-a515-4ae6-a3ec-662078aefff7",
            "participantTypeCode": 1
        },
        {
            "participantId": "8833e551-fff2-4913-82a7-b17edb990ab8",
            "person": {
                "id": "75640dc6-ff9b-4d38-88d0-5e16a21764ec",
                "name": {
                    "given": "Dan",
                    "family": "Kir"
                },
                "providerId": 126,
                "statusCode": 1,
                "contactTypeCode": 2,
                "phones": [
                    {
                        "id": "1f2c2f1a-f128-4527-a50a-2a32cf6b360a",
                        "use": "mobile",
                        "value": "+11231231212"
                    },
                    {
                        "id": "05d71505-3443-42f0-b684-65f2ebff8c6f",
                        "use": "home",
                        "value": "+11231231212"
                    }
                ]
            },
            "status": 1,
            "attendenceCode": 1,
            "personId": "75640dc6-ff9b-4d38-88d0-5e16a21764ec",
            "participantTypeCode": 2
        }
    ],
    "consultationId": 39839,
    "dismissed": false,
    "serviceTypeName": "Self-Scheduling",
    "availabilityBlockId": "ded6b738-0ef9-4c08-a41b-569fa48135dc",
    "waiveFee": false,
    "startTime": "2018-11-27T00:32:00-09:00",
    "endTime": "2018-11-27T00:34:00-09:00",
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
    "paymentRequisites": {
        "consultationAmount": 1700
    },
    "where": "+11231231212",
    "whereUse": "1",
    "serviceTypeId": 307
}
</pre>
