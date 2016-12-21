# Mobile SSO

## Purpose

The Mobile SSO module is used to ensure that mobile apps can connect to the SnapMD system with the proper security and authentication protocols.

The mobile application can be launched with the following URL: snapmdconnectedcare://?jwt=xxxxxxx

## Process

Mobile SSO incorporates three different processes: SSO authentication, registration, and password reset capability.

The client must implement these capabilities as their own custom API endpoints, which extend the capabilities of the SnapMD system specifically for that client. The names and strutures of the endpoints do not need to follow a specific pattern or naming convention, but they do need to implement certain things in order to work with the SnapMD system properly. Those specific things are listed in the following sections.

All of the following endpoints must be public, and return publicly available HTTP statuses for both successful and erroneous execution.

### SSO Authentication

In order to implement proper SSO authentication, a client must be able to do the following:

1. Authenticate a user and generate a JWT (JSON Web Token) if authentication is successful.
2. If the authentication is not successful, an error status should be returned.
3. The JWT should be used to call the SnapMD Account Management and SSO API in order to retrieve an access token.
4. If an access token cannot be retrieved, an error status should be returned.

The SSO authentication endpoint requires two critical fields, "Email" and "Password". "Email" is the user's email address, and "Password" is the user's password to get into the system.

The critical information needed to log into the SnapMD system is all of the following:

1. The client's base URL
2. The client hospital ID
3. The API ID
4. The API key

It is usually best to implement these pieces as part of a single object, but that is not required.

The SnapMD API function GetUserToken() should be used to retrieve a SnapMD system access token.

The following is an example of how this endpoint may be implemented:

	[HttpPost]
	// This is only an example path for this endpoint; it can be whatever the client chooses.
	[Route("sso/token")]
	// The critical fields are bundled into a LoginRequest object in this example.
	public async Task<ActionResult> Token(LoginRequest model)
	{
		// Check to make sure the email address and password are in fact present.
		if (!ModelState.IsValid || !model.IsValid)
		{
			ModelState.AddModelError("error", "Missing email username or password");
			return new HttpStatusCodeResult(HttpStatusCode.BadRequest, "Bad Request");
		}

		// Check if a user is in the system, and if not, return an error.
		var user = await _userManager.FindAsync(model.Email.Trim(), 1, 126);
		if (user == null)
		{
			ModelState.AddModelError("", "User not found.");
			return new HttpStatusCodeResult(HttpStatusCode.NotFound, "User not found.");
		}

		// Check if the user is disabled, and if so, return an error.
		if (user.IsDisabled())
		{
			ModelState.AddModelError("", "User is disabled.");
			return new HttpStatusCodeResult(HttpStatusCode.Unauthorized, "User is disabled.");
		}

		// Check whether the password is valid.
		if (!PasswordUtility.Verify(model.Password.Trim(), user.Password))
		{
			ModelState.AddModelError("", "Invalid password.");
			return new HttpStatusCodeResult(HttpStatusCode.Forbidden, "Invalid password.");
		}

		// Get the information required to log into the SnapMD system.
		// This critical information was listed above.
		// Use that information to get and return a SnapMD access token (with ISO date format).
		// If an error occurred, return an informative status code and message.
		var site = await GetSnapSite();
		try
		{
			var token = await GetUserToken(site, user.Email, PatientRoleName);
			return Content(JsonConvert.SerializeObject(token), "application/json");
		}
		catch (WebException ex)
		{
			if (ex.Status == WebExceptionStatus.ProtocolError)
			{
				var response = ex.Response as HttpWebResponse;
				if (response != null)
				{
					using (var reader = new StreamReader(response.GetResponseStream()))
					{
						return new HttpStatusCodeResult(response.StatusCode, reader.ReadToEnd());
					}
				}
			}
			return new HttpStatusCodeResult(HttpStatusCode.BadRequest, ex.Message);
		}
	}

### Registration

In order to implement proper SSO registration, a client must be able to do the following:

1. Register a user on the client system.
2. If the client system registration is successful, it should use the Administrative Functions API to register a user in the SnapMD system.
3. If the registration is not successful, an error status should be returned.

The following fields are required to be given to the endpoint for registering a user. These fields may be contained inside an object, but it is not essential for them to be.

1. FirstName
2. LastName
3. Email
4. Address
5. Mobile Number With Country Code
6. Gender
7. Password

The SnapMD API function RegisterPatient() should be used to actually register the patient. Since this makes a significant change to the SnapMD system, administrative privileges in the SnapMD system are required to run this endpoint. This applies even though the implementation of the endpoint is specific to a client.

Once registration is complete, a user token is returned, similar to how the authentication endpoint (described above) works.

The following is an example of how this endpoint may be implemented:

	[HttpPost]
	// This is only an example path for this endpoint; it can be whatever the client chooses.
	[Route("sso/account")]
	// The critical fields are bundled into a RegRequest object in this example.
	public async Task<ActionResult> Register(RegRequest request)
	{

		// Get the critical site information, then get a token and register the patient.
		// Otherwise, return an error message.
		var site = await GetSnapSite();
		var token = await GetAdminToken(site);
		var password = request.Password;
		try
		{
			await RegiterPatient(site, request, token.access_token);
		}
		catch (WebException ex)
		{
			if (ex.Status == WebExceptionStatus.ProtocolError)
			{
				var response = ex.Response as HttpWebResponse;
				if (response != null)
				{
					using (var reader = new StreamReader(response.GetResponseStream()))
					{
						return new HttpStatusCodeResult(response.StatusCode, reader.ReadToEnd());
					}
				}
                return new HttpStatusCodeResult(HttpStatusCode.BadRequest, ex.Message);
            }
		}

		// Update the user manager.
		var user = await _userManager.FindAsync(request.Email, (int)UserType.Customer, site.HospitalId);
		user.Password = PasswordUtility.HashPassword(password);
		await _userManager.Update(user).ConfigureAwait(false);

		// Return a login token.
		return await Token(new LoginRequest
		{
			Email = request.Email,
			Password = password,
		});
	}

### Password Reset

In order to implement password resets, a client must be able to do the following:

1. Verify the user's request
2. Send the user an email with which to reset their password

The SSO password reset endpoint requires one critical field, "Email", which is the user's email address. The implementation of this endpoint is completely client-specific; whatever is necessary for a particular client to be able to send a password reset email should be placed here. This can vary widely between clients.

### Obtaining the User Token

If a client wishes to implement their own version of obtaining a SnapMD system token, using the Account Management and SSO endpoint __v2/account/token?jwt={jwtToken}__, the following is one method by which it could be done, using four pieces of critical information defined earlier in the authentication section.

	private async Task<SerializableToken> GetUserToken(SnapSite site, string emailAddress, string roleName)
	{
		using (var wc = new WebClient())
		{
			wc.Headers[HttpRequestHeader.ContentType] = "application/json; charset=utf-8";
			wc.Headers.Add("X-Developer-Id", site.ApiId);
			wc.Headers.Add("X-Api-Key", site.ApiKey);
			string jwtToken;
			using (var rsa = GetRsa())
			{
				// Use the JwtCompiler class (included in this library) to generate the token.
				using (var jwt = new JwtCompiler("snapmd", rsa, roleName))
				{
					jwt.JwtSignOnUrl = "{0}";
					var email = emailAddress;
					jwtToken = await jwt.GetRedirectPath(email, email);
				}
			}
			var tokenUrl = $"{site.BaseUrl}/api/v2/account/token?jwt={jwtToken}";
			var resJson = await wc.DownloadStringTaskAsync(tokenUrl);

			var snapToken = JsonConvert.DeserializeObject<ApiResponseV2<SerializableToken>>(resJson);
			return snapToken.Data.First();
		}
	}