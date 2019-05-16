
## User Sessions

-----

### Create a User Session

*POST* `v3/auth/user-session`

###

<strong>Request</strong></p>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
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
	</tbody>
</table>
&nbsp;

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<caption>Parameters (Payload)</caption>
	<tbody>
		<tr>
			<td><strong>hospitalId</strong></td>
			<td>int</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td><strong>userTypeId</strong></td>
			<td>int</td>
			<td><em>patient 1, provider (staff) 2, snapmd admin 3</em></td>
		</tr>
		<tr>
			<td><strong>email</strong></td>
			<td>string</td>
			<td><em>username</em></td>
		</tr>
		<tr>
			<td><strong>password</strong></td>
			<td>string</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>interfaceTypeId</td>
			<td>int</td>
			<td><em>none 0, patient 1, provider 2, admin 3, snapmdadmin 4</em></td>
		</tr>
		<tr>
			<td>deviceId</td>
			<td>string</td>
			<td><em>device associated with the session, for renewal</em></td>
		</tr>
	</tbody>
</table>
<br />
<strong>Response</strong>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<tbody>
		<tr>
			<td>apiSessionId</td>
			<td><em>session id</em></td>
		</tr>
		<tr>
			<td>accessToken</td>
			<td><em>session token</em></td>
		</tr>
		<tr>
			<td>expires</td>
			<td><em>expiration date time</em></td>
		</tr>
	</tbody>
</table>

[Sample Request / Response](V3-API-User-Sessions-Samples)

-----

### Create a SSO User Session

*POST* `v3/auth/user-session/sso`

###

<strong>Request</strong></p>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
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
	</tbody>
</table>
&nbsp;

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<caption>Parameters (Payload)</caption>
	<tbody>
		<tr>
			<td><strong>hospitalId</strong></td>
			<td>int</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td><strong>userTypeId</strong></td>
			<td>int</td>
			<td><em>patient 1, provider (staff) 2, snapmd admin 3</em></td>
		</tr>
		<tr>
			<td><strong>jwt</strong></td>
			<td>string</td>
			<td><em>JWT Token</em></td>
		</tr>
		<tr>
			<td><strong>userSessionOptions</strong></td>
			<td>UserSessionOptions</td>
			<td>{"encryptedFields":<a href="SSO-Secured-Session-Option-and-Language-Parameters">"secure option"</a>, "language":"es"}</td>
		</tr>
	</tbody>
</table>
<br />
<strong>Response</strong>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<tbody>
		<tr>
			<td>apiSessionId</td>
			<td><em>session id</em></td>
		</tr>
		<tr>
			<td>accessToken</td>
			<td><em>session token</em></td>
		</tr>
		<tr>
			<td>expires</td>
			<td><em>expiration date time</em></td>
		</tr>
	</tbody>
</table>

[Sample Request / Response](V3-API-User-Sessions-Samples#create-access-token-with-jwt-token)

______
### Delete Current User Session

*DELETE* `v3/auth/user-session`

<strong>Request</strong>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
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
			<td><em>Bearer {{access_token}}</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

------

### Renew a User Session Based on Earlier Unclosed Session
#### NOTE: _Will be closed after renewed._
*POST* `v3/auth/user-sessions/renewal`

<strong>Request</strong>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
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
	</tbody>
</table>
&nbsp;

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<caption>Parameters (Payload)</caption>
	<tbody>
		<tr>
			<td><strong>hospitalId</strong></td>
			<td>int</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td><strong>userTypeId</strong></td>
			<td>int</td>
			<td><em>patient 1, provider (staff) 2, snapmd admin 3</em></td>
		</tr>
		<tr>
			<td><strong>email</strong></td>
			<td>string</td>
			<td><em>username</em></td>
		</tr>
		<tr>
			<td><strong>accessToken</strong></td>
			<td>string</td>
			<td>earlier unclosed session</td>
		</tr>
		<tr>
			<td><strong>deviceId</strong></td>
			<td>string</td>
			<td><em>device associated with the session, for renewal</em></td>
		</tr>
	</tbody>
</table>
<br />
<strong>Response</strong>

<table cellpadding="&quot;1&quot;" cellspacing="&quot;1&quot;">
	<tbody>
		<tr>
			<td>apiSessionId</td>
			<td><em>session id</em></td>
		</tr>
		<tr>
			<td>accessToken</td>
			<td><em>session token</em></td>
		</tr>
		<tr>
			<td>expires</td>
			<td><em>expiration date time</em></td>
		</tr>
	</tbody>
</table>
