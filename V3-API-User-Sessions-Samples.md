## User Sessions Samples


### Create Access Token

*POST* `v3/auth/user-sessions`

Request
<pre>
POST /api/v3/auth/user-sessions HTTP/1.1
Host: api.dev2.snapvcm.com
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Content-Type: application/json
cache-control: no-cache
Postman-Token: 52291c16-e052-44ec-997a-7d5192ee61df
{
	&quot;userTypeId&quot;:2,
	&quot;hospitalId&quot;:126,
	&quot;email&quot;:&quot;{{adminUser}}&quot;,
	&quot;password&quot;:&quot;{{adminPwd}}&quot;,
	&quot;interfaceTypeId&quot;: 3,
	&quot;deviceId&quot;: &quot;Postman:30336add-c604-4591-8ce2-0f417f656c10&quot;
}------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>


*** 

### Create Access Token with jwt token

*POST* `v3/auth/user-sessions/sso`

Request
<pre>
POST /api/v3/auth/user-sessions/sso HTTP/1.1
Host: api.dev2.snapvcm.com
X-Developer-Id:  {{apiDeveloperId}}
X-Api-Key:  {{apiKey}}
Content-Type: application/json
cache-control: no-cache
Postman-Token: 52291c16-e052-44ec-997a-7d5192ee61df
{
	&quot;hospitalId&quot;:126,
	&quot;jwt&quot;:&quot;{{jwtToken}}&quot;,
	"userSessionOptions":{"encryptedFields":"secOpBase64","language":null}
}------WebKitFormBoundary7MA4YWxkTrZu0gW--
</pre>

<hr />
Response

<pre>
{
    &quot;apiSessionId&quot;: &quot;747a39ce-6fed-4997-9f84-941a11760df4&quot;,
    &quot;accessToken&quot;: &quot;wcywfyZB5amkpyp83Syeschs7zCzXjI3uPdbh42tQd_ZY-4mE1jl3sIlFHP5CyPKkQJkI0TGBTfFvDRHCkS2RkfhxaIkToEj7XaCSLjBRi4QkQeTKj0OlS0YLgsc07ebhIpE8GldhtMtINMcRipnXqzu6wahooh5e6Hpy80N9l_LiDi6pasZSVfuAVEe-6AYLXzZjOs-79T-CKkPsQIr0XKkMc-wp5nIJFyh9G5Z8E1kPHV-17lupVbrKZO5BBrJMi1w1o1qk-rcybXLJStZE_NchD5HRiUlZI5pfJZKJYG-c-lpJ_7IvwTTwbT1XRM7k8IYfWYhbuKfCACsctlyn1jak0k31JA_ZwHuoiW4voxiFN2WLXq-Lg6ljydTmgzIWT5tKfuFuVF03G_Fb9ON8IUSrkzNlEVMmtscsr5fo6p-AxqkHcWUjD8WeqdTeOZVfJ9D2nY_KrqTrl5Mq5QFtKT8gkPwrIWeLW-Y1PNnpB8&quot;,
    &quot;expires&quot;: &quot;2018-11-29T15:58:02.0005981+00:00&quot;
}
</pre>
