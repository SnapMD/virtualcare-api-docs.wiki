<h3>Get a consultation for given consultationId.</h3>
<br />
<strong>GET v3/admin/consultations/{{consultationId}}</strong><br />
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
	</tbody>
</table>
&nbsp;<br />
&nbsp;
<table cellpadding="10" cellspacing="1">
	<caption>Parameters (QueryString)</caption>
	<tbody>
		<tr>
			<td>ops</td>
			<td>string</td>
			<td><em>comma separated values for additions fields to be included in the response.<br />
			possible values: [soapnote, medcodes, locations, all (all three)] </em></td>
		</tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
GET /api/v3/admin/consultations/39839?ops=all HTTP/1.1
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
    &quot;consultationId&quot;: 39839,
    &quot;hospitalId&quot;: 126,
    &quot;patient&quot;: {
        &quot;userId&quot;: 8546,
        &quot;patientId&quot;: 25802,
        &quot;firstName&quot;: &quot;Dan&quot;,
        &quot;lastName&quot;: &quot;Kir Patient&quot;,
        &quot;gender&quot;: &quot;M&quot;,
        &quot;dob&quot;: &quot;1900-01-01T00:00:00Z&quot;,
        &quot;person&quot;: {
            &quot;id&quot;: &quot;96a399e1-a515-4ae6-a3ec-662078aefff7&quot;,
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
                    &quot;id&quot;: &quot;d3fe1838-dfa0-482b-a6c2-7993be633e48&quot;,
                    &quot;use&quot;: &quot;mobile&quot;,
                    &quot;value&quot;: &quot;+11231231212&quot;
                }
            ]
        },
        &quot;patientAddress&quot;: {
            &quot;line1&quot;: &quot;1720 S Brand Blvd, Business Administration&quot;,
            &quot;line2&quot;: &quot;&quot;,
            &quot;city&quot;: &quot;Glendale&quot;,
            &quot;state&quot;: &quot;CA&quot;,
            &quot;stateCode&quot;: &quot;CA&quot;,
            &quot;postalCode&quot;: &quot;91204&quot;,
            &quot;country&quot;: &quot;US&quot;,
            &quot;countryCode&quot;: &quot;US&quot;,
            &quot;addressText&quot;: &quot;1720 S Brand Blvd, Business Administration, Glendale, CA 91204, US&quot;
        },
        &quot;encounterAddress&quot;: {
            &quot;line1&quot;: &quot;&quot;,
            &quot;line2&quot;: &quot;&quot;,
            &quot;city&quot;: &quot;&quot;,
            &quot;state&quot;: &quot;CA&quot;,
            &quot;stateCode&quot;: &quot;CA&quot;,
            &quot;postalCode&quot;: &quot;&quot;,
            &quot;country&quot;: &quot;USA&quot;,
            &quot;countryCode&quot;: &quot;US&quot;,
            &quot;addressText&quot;: &quot;CA, US&quot;
        }
    },
    &quot;provider&quot;: {
        &quot;userId&quot;: 8545,
        &quot;firstName&quot;: &quot;Dan&quot;,
        &quot;lastName&quot;: &quot;Kir&quot;,
        &quot;gender&quot;: &quot;M&quot;,
        &quot;person&quot;: {
            &quot;id&quot;: &quot;75640dc6-ff9b-4d38-88d0-5e16a21764ec&quot;,
            &quot;name&quot;: {
                &quot;given&quot;: &quot;Dan&quot;,
                &quot;family&quot;: &quot;Kir&quot;
            },
            &quot;providerId&quot;: 126,
            &quot;statusCode&quot;: 1,
            &quot;contactTypeCode&quot;: 2,
            &quot;phones&quot;: []
        }
    },
    &quot;encounterTypeCode&quot;: 3,
    &quot;concerns&quot;: [
        {
            &quot;concernCode&quot;: &quot;2305&quot;,
            &quot;concernText&quot;: &quot;Fever (100+)&quot;
        }
    ],
    &quot;consultationStatus&quot;: 73,
    &quot;consultationTime&quot;: &quot;2018-11-27T09:32:00Z&quot;,
    &quot;isScheduled&quot;: true,
    &quot;isNoCharge&quot;: false,
    &quot;isHealthPlanApply&quot;: false,
    &quot;consultationAmount&quot;: 1700,
    &quot;note&quot;: &quot;&quot;
}
</pre>
