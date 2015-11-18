## SnapMD Single Sign-on (SSO)

SnapMD provides JWT (JSON Web Token) authentication via asymmetrical authentication. Third-party developers will generate their own public/private key pair, and provided the public key to SnapMD developers, who will activate the account for SSO.

The architecture of our JWT option is similar to that [used by Zendesk](https://support.zendesk.com/hc/en-us/articles/204279616)

You start with a token that looks like this:

```
{
    "typ": "JWT",
    "alg": "http://www.w3.org/2001/04/xmldsig-more#hmac-sha512"
}.{
    "unique_name": "Aaron",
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

### C# example

The example below uses the `System.IdentityModel.Tokens` namespace.

        public virtual string Encode(string name, string email)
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
