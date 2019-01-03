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
                    "name": "O1L2",
                    "organizationId": 72,
                    "id": 83,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T23:57:06.8266667Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O1L3",
                    "organizationId": 72,
                    "id": 84,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T23:57:06.8266667Z",
                    "modifiedDate": "2019-01-02T23:57:06.8266667Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O1Loc1",
                    "organizationId": 72,
                    "id": 82,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T23:57:06.8266667Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org1-1",
            "organizationTypeId": 2,
            "id": 72,
            "statusCode": 1,
            "createdDate": "0001-01-01T00:00:00Z",
            "createdByUserId": 0
        },
        {
            "addresses": [],
            "hospitalId": 126,
            "locations": [
                {
                    "name": "O2L1",
                    "organizationId": 73,
                    "id": 85,
                    "statusCode": 1,
                    "createdDate": "2019-01-03T00:07:20.2033333Z",
                    "modifiedDate": "2019-01-03T00:07:20.2033333Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O2L2",
                    "organizationId": 73,
                    "id": 86,
                    "statusCode": 1,
                    "createdDate": "2019-01-03T00:07:20.2033333Z",
                    "modifiedDate": "2019-01-03T00:07:20.2033333Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org2",
            "organizationTypeId": 2,
            "id": 73,
            "statusCode": 1,
            "createdDate": "0001-01-01T00:00:00Z",
            "createdByUserId": 0
        }
    ],
    "total": 2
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
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationTypeId</td>
                    <td class="parameter-type">
                        2
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        <a href="Data-Models#statuscode-enum">StatusCode</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Locations</td>
                    <td class="parameter-type">
                                Collection of <a href="Data-Models#location">Location</a>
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
                    <td class="parameter-name">Id</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationTypeId</td>
                    <td class="parameter-type">
                        2
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        <a href="Data-Models#statuscode-enum">StatusCode</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Locations</td>
                    <td class="parameter-type">
                                Collection of <a href="Data-Models#location">Location</a>
                    </td>
                </tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
PUT /api/v2/client/organizations?syncLocations=true HTTP/1.1
Host: api.sandbox.connectedcare.md
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
cache-control: no-cache
Content-Type: application/json; charset=UTF-8
Postman-Token: c0acb400-6f5b-4685-b10e-1fa94f1fbbbd
{
    "id": 72,
    "name": "Org1-1",
    "organizationTypeId": 2,
    "statusCode": 1,
    "locations": [
        {
            "id": 82,
            "name": "O1Loc1",
            "statusCode": 1
        },
        {
            "id": 83,
            "name": "O1L2",
            "statusCode": 1
        },
        {
            "name": "O1L3",
            "statusCode": 1
        }
    ]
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
                    "name": "O1Loc1",
                    "organizationId": 72,
                    "id": 82,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T23:57:06.8276704Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O1L2",
                    "organizationId": 72,
                    "id": 83,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T21:13:36.54Z",
                    "modifiedDate": "2019-01-02T23:57:06.8276704Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                },
                {
                    "name": "O1L3",
                    "organizationId": 72,
                    "id": 84,
                    "statusCode": 1,
                    "createdDate": "2019-01-02T23:57:06.8276704Z",
                    "modifiedDate": "2019-01-02T23:57:06.8276704Z",
                    "createdByUserId": 31630,
                    "modifiedByUserId": 31630
                }
            ],
            "name": "Org1-1",
            "organizationTypeId": 2,
            "id": 72,
            "statusCode": 1,
            "createdDate": "2019-01-02T21:13:36.54Z",
            "modifiedDate": "2019-01-02T23:57:06.8276704Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 1
}
</pre>

<hr />

<h3>Get locations for logged in user's hospital.</h3>
<br />
<strong>GET v2/locations</strong><br />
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
<br />
<br />
<strong>sample request</strong>

<pre>
GET /api/v2/locations HTTP/1.1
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
            "name": "O1L3+1",
            "organizationId": 72,
            "id": 84,
            "statusCode": 1,
            "createdDate": "2019-01-02T23:57:06.827Z",
            "modifiedDate": "2019-01-03T00:24:48.227Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        },
        {
            "name": "O1Loc1-1",
            "organizationId": 72,
            "id": 82,
            "statusCode": 1,
            "createdDate": "2019-01-02T21:13:36.54Z",
            "modifiedDate": "2019-01-03T00:24:48.227Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        },
        {
            "name": "O2L1",
            "organizationId": 73,
            "id": 85,
            "statusCode": 1,
            "createdDate": "2019-01-03T00:07:20.203Z",
            "modifiedDate": "2019-01-03T00:07:20.203Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        },
        {
            "name": "O2L2",
            "organizationId": 73,
            "id": 86,
            "statusCode": 1,
            "createdDate": "2019-01-03T00:07:20.203Z",
            "modifiedDate": "2019-01-03T00:07:20.203Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 4
}
</pre>

<hr />

<h3>Create a new location.</h3>
<br />
<strong>POST v2/client/locations</strong><br />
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
                    <td class="parameter-name">OrganizationId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        <a href="Data-Models#statuscode-enum">StatusCode</a>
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
    "organizationId": 73,
    "name": "O2Loc3",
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
            "name": "O2Loc3",
            "organizationId": 73,
            "id": 87,
            "statusCode": 1,
            "createdDate": "2019-01-03T19:00:54.4878473Z",
            "modifiedDate": "2019-01-03T19:00:54.4878473Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 1
}
</pre>
<hr />
<h3>Update a location name and status.</h3>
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
<table cellpadding="10" cellspacing="1">
	<caption>Body Parameters</caption>
	<tbody>
                <tr>
                    <td class="parameter-name">OrganizationId</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Id</td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Name</td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StatusCode</td>
                    <td class="parameter-type">
                        <a href="Data-Models#statuscode-enum">StatusCode</a>
                    </td>
                </tr>
	</tbody>
</table>
<br />
<strong>sample request</strong>

<pre>
PUT /api/v2/client/locations HTTP/1.1
Host: api.sandbox.connectedcare.md
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Authorization:  Bearer {{accessToken}}
cache-control: no-cache
Content-Type: application/json; charset=UTF-8
Postman-Token: c0acb400-6f5b-4685-b10e-1fa94f1fbbbd
{
    "organizationId": 73,
    "id": 87,
    "name": "O2Loc3-1",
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
            "name": "O2Loc3-1",
            "organizationId": 73,
            "id": 87,
            "statusCode": 1,
            "createdDate": "2019-01-03T19:00:54.487Z",
            "modifiedDate": "2019-01-03T19:20:00.1017855Z",
            "createdByUserId": 31630,
            "modifiedByUserId": 31630
        }
    ],
    "total": 1
}
</pre>
