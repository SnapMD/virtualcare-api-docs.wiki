For clients that maintain their own customer login system, we offer the ability to conduct [single sign-on (SSO)](https://en.wikipedia.org/wiki/Single_sign-on) through our system. This will make the use of the VCM system more seamless to patients and enable you more control over who can access consultations.

Our SSO is handled via [JSON Web Token (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) using asymmetrical authentication. What this means, is we offer a way for you to log users into our system that is both easy to use and secure. It also is simple enough that it should fit into most systems with minimal work.


## Requirements for SSO

While you don't need to have API access to implement SSO, the VCM system needs to have a matching account for the patient. In practice, this usually means that you will need to create the patient's account via our API. You can find out how that part works with our [patient management examples](Patient-Management).

When you request for SSO to be setup for your site, we will need the public half of a 2048 bit RSA keypair and the issuer name you will be using in your JWT data. Instructions for these both can be provided when you request SSO be enabled.

The keypair is used for cryptographically signing the JWT data and ensuring that the login request is from your servers. This also prevents an attacker from tampering with the JWT data.

The issuer name is how we match your request to the correct public key we have on file and your site.

## Using JWT

For most purposes, we recommend using a JWT library in the programming language your site is using. While it is possible to build the token manually, there is more chance for coding errors to happen. You can find a great list of JWT libraries at [JWT.io](https://jwt.io/#libraries-io). Make sure the library you pick supports RS256 along with signing, and you'll have everything you need for generating the data.

### JWT Requirements

While there are many fields that can be used in JWT, there are only a few required minimum fields that we currently verify. They are as follows:

* email - (string) The e-mail address for the user. This is used to identify the account in the VCM system.
* role - (string) The role of the user to be logged on. Currently, only "patient" is supported.
* iss - (string) The issuer. This should be the issuer name that you verified with SnapMD support when setting up SSO.
* aud - (string) The audience for this token. It should always be "snapmd".
* exp - (integer) A timestamp ([UNIX time](https://en.wikipedia.org/wiki/Unix_time)) indicating a time after which the token should be considered invalid. We recommend it be the current time plus 5-15 minutes. You can use longer expiration periods in sandbox for troubleshooting.

*Note:* We do not check the referer header or do any source restriction on SSO calls. We verify the token by the cryptographic signature on it. As such, the private key you use for signing must be protected at all times. With it, an attacker can impersonate any patient on your VCM site.


### Using the JWT Token String

Once you feed the data into the JWT library you're using, you'll get back a string of characters. This is the signed token that allows the patient to log in directly.

You will combine this JWT token with your website address to create the login URL that the user will access. The format is `https://DOMAIN/customer.access?jwt=TOKEN` where "DOMAIN" is the domain for your VCM site and TOKEN is the JWT token you created for the patient.

Simply redirect the user to this login URL, or provide a clickable link that will take them to it, and the user will be taken to their patient homepage on the VCM system.
