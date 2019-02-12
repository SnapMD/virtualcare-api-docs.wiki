<h3>Get a list availability blocks for given parameters.</h3>

<strong>GET v2.1/clinicians/availability-blocks</strong><br />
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
			<td><em>default Today</em></td>
		</tr>
		<tr>
			<td>endDate</td>
			<td>datetime</td>
			<td><em>default startDate + 1 year</em></td>
		</tr>
                <tr>
                    <td>clinicianIds</td>
                    <td>int (array)</td>
                    <td>optional, array of clinician userIds</td>
                </tr>
	</tbody>
</table>
<br />

<strong>sample request</strong>
<pre>
GET /api/v2.1/clinicians/availability-blocks?startDate=2019-02-12&endDate=2019-02-19&clinicianIds=2338 HTTP/1.1
Host: api.qa2.snapvcm.com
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
{
    "data": [
        {
            "id": "e6a190fa-7ab8-421b-b5f0-ef7fa2e715d5",
            "rule": {
                "id": "6d06e520-42cc-4781-a1c0-f34a8a833662",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T23:54:53.403Z",
                "modifiedDate": "2019-02-08T19:35:10.74Z",
                "fromDate": "2019-02-07T23:00:00-09:00",
                "toDate": "2019-03-01T19:00:00-09:00",
                "repeatInterval": 1,
                "repeatOn": [
                    2,
                    3,
                    4,
                    5,
                    6
                ],
                "repeatPeriod": 1
            },
            "clinician": {
                "availabilityBlockId": "e6a190fa-7ab8-421b-b5f0-ef7fa2e715d5",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T14:54:54.68-09:00",
                "modifiedDate": "2019-02-08T10:35:11.587-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "modifiedByUserId": 2338,
            "createdDate": "2019-02-05T14:54:54.68-09:00",
            "modifiedDate": "2019-02-08T10:35:11.587-09:00",
            "modifiedByUserName": "Jay Lee",
            "endTime": "2019-02-12T19:00:00-09:00",
            "startTime": "2019-02-12T10:30:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "c6380e5b-5909-44cc-9917-662b3387c2b2",
            "clinician": {
                "availabilityBlockId": "c6380e5b-5909-44cc-9917-662b3387c2b2",
                "createdByUserId": 2338,
                "createdDate": "2019-02-12T12:08:03.017-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "createdDate": "2019-02-12T12:08:03.017-09:00",
            "endTime": "2019-02-12T21:00:00-09:00",
            "startTime": "2019-02-12T19:00:00-09:00",
            "allowOnDemandAppt": false,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
            "clinician": {
                "availabilityBlockId": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
                "createdByUserId": 2301,
                "createdDate": "2019-02-12T12:26:17.897-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2301,
            "createdDate": "2019-02-12T12:26:17.897-09:00",
            "endTime": "2019-02-12T22:00:00-09:00",
            "startTime": "2019-02-12T21:00:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "b0780d0c-c2c1-4ab2-af24-0fc97e9ec512",
            "clinician": {
                "availabilityBlockId": "b0780d0c-c2c1-4ab2-af24-0fc97e9ec512",
                "createdByUserId": 2301,
                "createdDate": "2019-02-12T12:22:15.34-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2301,
            "createdDate": "2019-02-12T12:22:15.34-09:00",
            "endTime": "2019-02-13T00:00:00-09:00",
            "startTime": "2019-02-12T23:00:00-09:00",
            "allowOnDemandAppt": false,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "f219f0f2-5bcd-4a36-9c36-e00cf214f582",
            "clinician": {
                "availabilityBlockId": "f219f0f2-5bcd-4a36-9c36-e00cf214f582",
                "createdByUserId": 2338,
                "createdDate": "2019-02-12T10:48:16.973-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "createdDate": "2019-02-12T10:48:16.973-09:00",
            "endTime": "2019-02-13T10:30:00-09:00",
            "startTime": "2019-02-13T07:00:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "eaed02f2-a54e-4f4e-ab85-335fcc973aa5",
            "rule": {
                "id": "6d06e520-42cc-4781-a1c0-f34a8a833662",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T23:54:53.403Z",
                "modifiedDate": "2019-02-08T19:35:10.74Z",
                "fromDate": "2019-02-07T23:00:00-09:00",
                "toDate": "2019-03-01T19:00:00-09:00",
                "repeatInterval": 1,
                "repeatOn": [
                    2,
                    3,
                    4,
                    5,
                    6
                ],
                "repeatPeriod": 1
            },
            "clinician": {
                "availabilityBlockId": "eaed02f2-a54e-4f4e-ab85-335fcc973aa5",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T14:54:54.68-09:00",
                "modifiedDate": "2019-02-08T10:35:11.587-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "modifiedByUserId": 2338,
            "createdDate": "2019-02-05T14:54:54.68-09:00",
            "modifiedDate": "2019-02-08T10:35:11.587-09:00",
            "modifiedByUserName": "Jay Lee",
            "endTime": "2019-02-13T19:00:00-09:00",
            "startTime": "2019-02-13T10:30:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "e803adec-9254-45a3-ae9d-b6b95dae715e",
            "rule": {
                "id": "6d06e520-42cc-4781-a1c0-f34a8a833662",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T23:54:53.403Z",
                "modifiedDate": "2019-02-08T19:35:10.74Z",
                "fromDate": "2019-02-07T23:00:00-09:00",
                "toDate": "2019-03-01T19:00:00-09:00",
                "repeatInterval": 1,
                "repeatOn": [
                    2,
                    3,
                    4,
                    5,
                    6
                ],
                "repeatPeriod": 1
            },
            "clinician": {
                "availabilityBlockId": "e803adec-9254-45a3-ae9d-b6b95dae715e",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T14:54:54.68-09:00",
                "modifiedDate": "2019-02-08T10:35:11.587-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "modifiedByUserId": 2338,
            "createdDate": "2019-02-05T14:54:54.68-09:00",
            "modifiedDate": "2019-02-08T10:35:11.587-09:00",
            "modifiedByUserName": "Jay Lee",
            "endTime": "2019-02-14T19:00:00-09:00",
            "startTime": "2019-02-14T10:30:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "439730ec-1993-4af0-b408-4c8102d9367f",
            "rule": {
                "id": "6d06e520-42cc-4781-a1c0-f34a8a833662",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T23:54:53.403Z",
                "modifiedDate": "2019-02-08T19:35:10.74Z",
                "fromDate": "2019-02-07T23:00:00-09:00",
                "toDate": "2019-03-01T19:00:00-09:00",
                "repeatInterval": 1,
                "repeatOn": [
                    2,
                    3,
                    4,
                    5,
                    6
                ],
                "repeatPeriod": 1
            },
            "clinician": {
                "availabilityBlockId": "439730ec-1993-4af0-b408-4c8102d9367f",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T14:54:54.68-09:00",
                "modifiedDate": "2019-02-08T10:35:11.6-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "modifiedByUserId": 2338,
            "createdDate": "2019-02-05T14:54:54.68-09:00",
            "modifiedDate": "2019-02-08T10:35:11.6-09:00",
            "modifiedByUserName": "Jay Lee",
            "endTime": "2019-02-15T19:00:00-09:00",
            "startTime": "2019-02-15T10:30:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        },
        {
            "id": "79998792-cf3c-475e-bec4-5ffb4114bf45",
            "rule": {
                "id": "6d06e520-42cc-4781-a1c0-f34a8a833662",
                "createdByUserId": 2338,
                "modifiedByUserId": 2338,
                "createdDate": "2019-02-05T23:54:53.403Z",
                "modifiedDate": "2019-02-08T19:35:10.74Z",
                "fromDate": "2019-02-07T23:00:00-09:00",
                "toDate": "2019-03-01T19:00:00-09:00",
                "repeatInterval": 1,
                "repeatOn": [
                    2,
                    3,
                    4,
                    5,
                    6
                ],
                "repeatPeriod": 1
            },
            "clinician": {
                "availabilityBlockId": "79998792-cf3c-475e-bec4-5ffb4114bf45",
                "createdByUserId": 2338,
                "createdDate": "2019-02-08T10:35:11.6-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "createdDate": "2019-02-08T10:35:11.6-09:00",
            "endTime": "2019-02-18T19:00:00-09:00",
            "startTime": "2019-02-18T10:30:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        }
    ],
    "total": 9
}
</pre>
<hr />

<h3>Get an availability-block for given availabilityBlockId.</h3>
<br />
<strong>GET v2.1/clinicians/availability-blocks/{{availabilityBlockId}}</strong><br />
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
GET /api/v2.1/clinicians/availability-blocks/c6380e5b-5909-44cc-9917-662b3387c2b2 HTTP/1.1
Host: api.qa2.snapvcm.com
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
    "data": [
        {
            "id": "c6380e5b-5909-44cc-9917-662b3387c2b2",
            "clinician": {
                "availabilityBlockId": "c6380e5b-5909-44cc-9917-662b3387c2b2",
                "createdByUserId": 2338,
                "createdDate": "2019-02-12T12:08:03.0166667-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2338,
            "createdDate": "2019-02-12T12:08:03.017-09:00",
            "endTime": "2019-02-12T21:00:00-09:00",
            "startTime": "2019-02-12T19:00:00-09:00",
            "allowOnDemandAppt": false,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        }
    ],
    "total": 1
}
</pre>
<hr />

<h3>Create an availability-block.</h3>
<br />
<strong>POST v2.1/clinicians/availability-blocks</strong><br />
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
			<td>optional, timezone of time fields in request and response.<br />default: UTC</td>
		</tr>
	</tbody>
</table>
&nbsp;
<br />

<table cellpadding="1" cellspacing="1">
	<caption>Parameters (Body)</caption>
	<tbody>
		<tr>
			<td>startDate</td>
			<td>datetime</td>
			<td><strong>required</stron></td>
		</tr>
		<tr>
			<td>endDate</td>
			<td>datetime</td>
			<td><strong>required</stron></td>
		</tr>
                <tr>
                    <td>clinician</td>
                    <td>{clinicianId:int, locked:bool, private:bool}</td>
                    <td><strong>required</stron></td>
                </tr>
		<tr>
			<td>allowOnDemandAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>allowProviderAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>allowSelfAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>isAllDay</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>isAvailable</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>optimizationTypeCodeId</td>
			<td>int</td>
			<td>1 single booking, 2 double booking</td>
		</tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>
<pre>
POST /api/v2.1/clinicians/availability-blocks HTTP/1.1
Host: api.qa2.snapvcm.com
Content-Type: application/json; charset=UTF-8
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
time-zone:  Alaskan Standard Time
cache-control: no-cache
Postman-Token: b8c81053-3c40-49c6-bb89-eb209becf77f
{
	"isAllDay":false,
	"allowOnDemandAppt":true,
	"allowProviderAppt":true,
	"allowSelfAppt":true,
	"isAvailable":true,
	"optimizationTypeCodeId":1,
	"clinician":{
		"clinicianId":2338,
		"locked":false,
		"private":false
	},
	"startTime":"2019-02-12T21:00:00",
	"endTime":"2019-02-12T22:00:00"
}------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>
<br />
<strong>sample response</strong>:
<pre>
{
    "data": [
        {
            "id": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
            "clinician": {
                "availabilityBlockId": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
                "createdByUserId": 2301,
                "createdDate": "2019-02-12T12:26:17.896971-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2301,
            "createdDate": "2019-02-12T12:26:17.896971-09:00",
            "endTime": "2019-02-12T22:00:00-09:00",
            "startTime": "2019-02-12T21:00:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": true,
            "isAvailable": true,
            "optimizationTypeCode": 0
        }
    ],
    "total": 1
}
</pre>
<hr />

<h3>Update an availability-block.</h3>
<br />
<strong>PUT v2.1/clinicians/availability-blocks/{{availabilityBlockId}}</strong><br />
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
			<td>optional, timezone of time fields in request and response.<br />default: UTC</td>
		</tr>
	</tbody>
</table>
&nbsp;
<br />

<table cellpadding="1" cellspacing="1">
	<caption>Parameters (Body)</caption>
	<tbody>
		<tr>
			<td>startDate</td>
			<td>datetime</td>
			<td><strong>required</stron></td>
		</tr>
		<tr>
			<td>endDate</td>
			<td>datetime</td>
			<td><strong>required</stron></td>
		</tr>
                <tr>
                    <td>clinician</td>
                    <td>{clinicianId:int, locked:bool, private:bool}</td>
                    <td><strong>required</stron></td>
                </tr>
		<tr>
			<td>allowOnDemandAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>allowProviderAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>allowSelfAppt</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>isAllDay</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>isAvailable</td>
			<td>bool</td>
			<td>default: false</td>
		</tr>
		<tr>
			<td>optimizationTypeCodeId</td>
			<td>int</td>
			<td>1 single booking, 2 double booking</td>
		</tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>
<pre>
PUT /api/v2.1/clinicians/availability-blocks/e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9 HTTP/1.1
Host: api.qa2.snapvcm.com
Content-Type: application/json; charset=UTF-8
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
time-zone:  Alaskan Standard Time
cache-control: no-cache
Postman-Token: b8c81053-3c40-49c6-bb89-eb209becf77f
{
	"isAllDay":false,
	"allowOnDemandAppt":true,
	"allowProviderAppt":true,
	"allowSelfAppt":false,
	"isAvailable":true,
	"optimizationTypeCodeId":1,
	"clinician":{
		"clinicianId":2338,
		"locked":false,
		"private":false
	},
	"startTime":"2019-02-12T21:00:00",
	"endTime":"2019-02-12T22:00:00"
}------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>
<br />
<strong>sample response</strong>:
<pre>
{
    "data": [
        {
            "id": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
            "clinician": {
                "availabilityBlockId": "e41364d1-9f78-4143-9dbd-4b1c1d7bcdd9",
                "createdByUserId": 2301,
                "modifiedByUserId": 2301,
                "createdDate": "2019-02-12T12:26:17.8966667-09:00",
                "modifiedDate": "2019-02-12T13:10:11.4026518-09:00",
                "clinicianId": 2338,
                "locked": false,
                "private": false
            },
            "createdByUserId": 2301,
            "modifiedByUserId": 2301,
            "createdDate": "2019-02-12T12:26:17.897-09:00",
            "modifiedDate": "2019-02-12T13:10:11.4026518-09:00",
            "modifiedByUserName": "First Last",
            "endTime": "2019-02-12T22:00:00-09:00",
            "startTime": "2019-02-12T21:00:00-09:00",
            "allowOnDemandAppt": true,
            "allowProviderAppt": true,
            "allowSelfAppt": false,
            "isAvailable": true,
            "optimizationTypeCode": 0
        }
    ],
    "total": 1
}
</pre>
