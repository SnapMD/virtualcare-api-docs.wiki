<p><strong>v3/auth/user-sessions</strong><br />
<br />
<strong>Method: POST</strong></p>

<p>Create a user session.</p>
<strong>Request</strong>

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:500px&quot;>
	<caption>Headers</caption>
	<tbody>
		<tr>
			<td>X-Developer-Id</td>
			<td><em>developer id</em></td>
		</tr>
		<tr>
			<td>X-Api-Key</td>
			<td><em>api key</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:600px&quot;>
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

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:500px&quot;>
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
&nbsp;

<hr /><strong>Endpoint</strong>

<p><strong>v3/auth/user-sessions</strong><br />
<br />
<strong>Method: DELETE</strong></p>

<p>Delete current user session.</p>
<strong>Request</strong>

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:500px&quot;>
	<caption>Headers</caption>
	<tbody>
		<tr>
			<td>X-Developer-Id</td>
			<td><em>developer id</em></td>
		</tr>
		<tr>
			<td>X-Api-Key</td>
			<td><em>api key</em></td>
		</tr>
		<tr>
			<td>Authorization</td>
			<td><em>Bearer {{access_token}}</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

<hr /><strong>Endpoint</strong>

<p><strong>v3/auth/user-sessions/renewal</strong><br />
<br />
<strong>Method: POST</strong></p>

<p>Renew a user session base on earlier unclosed session.&nbsp; earlier session will be closed after renewed.</p>
<strong>Request</strong>

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:500px&quot;>
	<caption>Headers</caption>
	<tbody>
		<tr>
			<td>X-Developer-Id</td>
			<td><em>developer id</em></td>
		</tr>
		<tr>
			<td>X-Api-Key</td>
			<td><em>api key</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:600px&quot;>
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

<table border=&quot;1&quot; cellpadding=&quot;1&quot; cellspacing=&quot;1&quot; style=&quot;width:500px&quot;>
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
