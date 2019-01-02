<h3>Get organizations by current user's hospital.</h3>
<br />
<strong>GET v2/organizations</strong><br />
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
	<caption>URI Parameters</caption>
	<tbody>
                <tr>
                    <td class="parameter-name">includeLocations</td>
                    <td class="parameter-type">
                        boolean
                    </td>
                    <td class="parameter-annotations">
                                <p>Default value is True</p>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">includeDeleted</td>
                    <td class="parameter-type">
                        boolean
                    </td>
                    <td class="parameter-annotations">
                                <p>Default value is False</p>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">idsToLoadLocations</td>
                    <td class="parameter-type">
                        string
                    </td>
                    <td class="parameter-annotations">
                                <p>Space separated organization ids.  Default value is empty string</p>
                    </td>
                </tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
GET /api/v2/organizations HTTP/1.1
Host: api.sandbox.connectedcare.md
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
cache-control: no-cache
Postman-Token: 5738c8d8-7872-4ecb-b256-d584c8f711ed
</pre>
<br />
<strong>sample response</strong>:

<pre>
{
    "data": [
        {
            "addresses": [],
            "hospitalId": 126,
            "locations": [
                {
                    "name": "Loc1",
                    "organizationId": 72,
                    "id": 82,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T21:13:36.54Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O2L2",
                    "organizationId": 72,
                    "id": 83,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T21:13:36.54Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org1",
            "organizationTypeId": 2,
            "id": 72,
            "statusCode": 1,
            "createdDate": "0001-01-01T00:00:00Z",
            "createdByUserId": 0
        }
    ],
    "total": 1
}
</pre>

<hr />

<h3>Create a new organization along with its locations.</h3>
<br />
<strong>POST v2/client/organizations</strong><br />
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
	<caption>Body Parameters</caption>
	<tbody>
                <tr>
                    <td class="parameter-name">HospitalId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Locations</td>
                    <td class="parameter-type">
                                Collection of <a href="/api/Help/ResourceModel?modelName=Location">Location</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationType</td>
                    <td class="parameter-type">
                        2
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationTypeId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        1
                    </td>
                </tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
POST /api/v2/client/organizations HTTP/1.1
Host: api.sandbox.connectedcare.md
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
cache-control: no-cache
Content-Type: application/json; charset=UTF-8
Postman-Token: c0acb400-6f5b-4685-b10e-1fa94f1fbbbd
{
    "hospitalId": 126,
    "locations": [
        {
            "name": "Loc1",
            "statusCode": 1
        },
        {
            "name": "O2L2",
            "statusCode": 1
        }
    ],
    "name": "Org1",
    "organizationTypeId": 2,
    "statusCode": 1
}
------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>
<br />
<strong>sample response</strong>:

<pre>
{
    "data": [
        {
            "addresses": [],
            "hospitalId": 126,
            "locations": [
                {
                    "name": "Loc1",
                    "organizationId": 72,
                    "id": 82,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.5383856Z",
                    "modifiedDate": "2019-01-02T21:13:36.5383856Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O2L2",
                    "organizationId": 72,
                    "id": 83,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.5383856Z",
                    "modifiedDate": "2019-01-02T21:13:36.5383856Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org1",
            "organizationTypeId": 2,
            "id": 72,
            "statusCode": 1,
            "createdDate": "2019-01-02T21:13:36.5383856Z",
            "modifiedDate": "2019-01-02T21:13:36.5383856Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 1
}
</pre>
<hr />
<h3>Update a organization and its locations (optional if syncLocations == true).</h3>
<br />
<strong>PUT v2/client/organizations</strong><br />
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
	<caption>URI Parameters</caption>
	<tbody>
                <tr>
                    <td class="parameter-name">syncLocations</td>
                    <td class="parameter-type">
                        boolean
                    </td>
                    <td class="parameter-annotations">
                                <p>Default value is False</p>
                    </td>
                </tr>
	</tbody>
</table>
<br />
<table cellpadding="10" cellspacing="1">
	<caption>Body Parameters</caption>
	<tbody>
                <tr>
                    <td class="parameter-name">HospitalId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Locations</td>
                    <td class="parameter-type">
                                Collection of <a href="/api/Help/ResourceModel?modelName=Location">Location</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationType</td>
                    <td class="parameter-type">
                        2
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationTypeId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        1
                    </td>
                </tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
POST /api/v2/client/organizations HTTP/1.1
Host: api.sandbox.connectedcare.md
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
cache-control: no-cache
Content-Type: application/json; charset=UTF-8
Postman-Token: c0acb400-6f5b-4685-b10e-1fa94f1fbbbd
{
    "hospitalId": 126,
    "locations": [
        {
            "name": "Loc1",
            "statusCode": 1
        },
        {
            "name": "O2L2",
            "statusCode": 1
        }
    ],
    "name": "Org1",
    "organizationTypeId": 2,
    "statusCode": 1
}
------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>
<br />
<strong>sample response</strong>:

<pre>
{
    "data": [
        {
            "addresses": [],
            "hospitalId": 126,
            "locations": [
                {
                    "name": "Loc1",
                    "organizationId": 72,
                    "id": 82,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.5383856Z",
                    "modifiedDate": "2019-01-02T21:13:36.5383856Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O2L2",
                    "organizationId": 72,
                    "id": 83,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.5383856Z",
                    "modifiedDate": "2019-01-02T21:13:36.5383856Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org1",
            "organizationTypeId": 2,
            "id": 72,
            "statusCode": 1,
            "createdDate": "2019-01-02T21:13:36.5383856Z",
            "modifiedDate": "2019-01-02T21:13:36.5383856Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 1
}
</pre>
