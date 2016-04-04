## SnapMD Single Sign-on (SSO)

SnapMD provides JWT (JSON Web Token) authentication via asymmetrical authentication. 

### JWT implementation

The architecture of our JWT option is similar to that [used by Zendesk](https://support.zendesk.com/hc/en-us/articles/204279616)

You start with a token that looks like this:

```JSON
{
    "typ": "JWT",
    "alg": "RS256"
}.{
    "unique_name": "Aaron", // not used
    "email": "aaron.lord@snap.md",
    "role": "patient",
    "iss": "flashmd",
    "aud": "snapmd",
    "exp": "1445382649"
};
```

This payload is then encrypted using the private key, and appended to a querystring

    https://sandbox.connectedcare.md/customer.access?jwt=token_goes_here
    
Once you have the querystring, nothing fancy is required, such as a web service call or anything. The customer access handler can be accessed via a regular HTTP GET request through a browser.

### Generating encryption keys

Third-party developers will generate their own 2048-bit RSA public/private key pair and provide the *public key* to SnapMD developers who will then activate the account for SSO.  **Please note that the public key needs to be provided in PEM or XML format.**

Mac and Linux users can use `ssh-keygen` to generate a key.

Windows users can generate a new key from Powershell:

Instantiate a new RSA instance:

    PS C:\projects> $rsa = New-Object System.Security.Cryptography.RSACryptoServiceProvider -ArgumentList 2048

Generate your private key and store it in a safe place:

    PS C:\projects> $rsa.ToXmlString($true)

Generate your public key and send it to SnapMD using the SSO request form in Zendesk:

    PS C:\projects> $rsa.ToXmlString($false)

### C# example

The example below uses the `System.IdentityModel.Tokens` namespace.

```C#
public virtual string Encode(string name, string email)
{
    var handler = new JwtSecurityTokenHandler();

    if (_token == null)
    {
        var tk421 = BuildToken(name, email);
        _token = tk421 as JwtSecurityToken;
    }

    return handler.WriteToken(_token);
}

protected override SecurityToken BuildToken(string name, string email)
{
    var claimList = new List<Claim>
    {
        new Claim(ClaimTypes.Name, name),
        new Claim(ClaimTypes.Email, email),
        new Claim(ClaimTypes.Role, "patient")
    };

    var handler = new JwtSecurityTokenHandler();

    var tk421 = handler.CreateToken(

        subject: new ClaimsIdentity(claimList),
        signingCredentials:
            new SigningCredentials(_key,
             SecurityAlgorithms.RsaSha256Signature,
             SecurityAlgorithms.Sha1Digest),

        signatureProvider: new AsymmetricSignatureProvider(_key, SecurityAlgorithms.RsaSha1Signature, true),
        audience: "snapmd",
        issuer: "flashmd");
    return tk421;
}
```

### PHP Example
​
The example below uses the [PHP-JWT](https://github.com/firebase/php-jwt) library to create and encrypt the token. It is returned as $token. It also builds the login URI to which the user needs to be redirected as $loginUri.
​
```PHP
use \Firebase\JWT\JWT;
​
function createToken($emailAddress, $userRole, $issuer, $audience, $expireAt, $privateKey) {
    $token = array(
        "email" => $emailAddress,
        "role" => $userRole,
        "iss" => $issuer,
        "aud" => $audience,
        "exp" => $expireAt,
    );
​
    $jwt = JWT::encode($token, $privateKey, 'RS256');
​
    return $jwt;
}

function buildLoginUri($websiteDomain, $accessToken) {
	return 'https://' . $websiteDomain . '/customer.access?jwt=' . $accessToken;
}
​
$email = 'jdoe@example.com';
$role = 'patient';
$expires = time() + 60; //Expire 60 seconds after issuing
$domain = 'example.connectedcare.md'; //The domain of the hospital
​
$privateKey = openssl_pkey_get_private('file://' . __DIR__ . '/private.key');
​
$token = createToken($email, $role, 'examplehealth', 'snapmd', $expires, $privateKey);

$loginUri = buildLoginUri($domain, $token);
```

### Python Example
​
The example below uses the [pyjwt](https://github.com/jpadilla/pyjwt/) library to create and encrypt the token. It is returned as encodedToken. It also builds the login URI to which the user needs to be redirected as loginUri.
​
```python
#!/bin/python
import time
import jwt
​
def create_token(email, role, issuer, audience, expires, pk):
    token = {'email': email, 'role': role, 'iss': issuer, 'aud': audience, 'exp': expires}
    return jwt.encode(token, pk, algorithm='RS256')
​
def build_login_uri(domain, token):
    return 'https://' + domain + '/customer.access?jwt=' + token
​
email = 'jdoe@example.com'
role = 'patient'
expires = int(time.time()) + 60 #Expire 60 seconds after issuing
domain = 'example.connectedcare.md'
​
with open('private.key', 'rb') as pkFile:
    privateKey = pkFile.read()
​
encodedToken = create_token(email, role, 'examplehealth', 'snapmd', expires, privateKey)
​
loginUri = build_login_uri(domain, encodedToken)
```