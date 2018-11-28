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
