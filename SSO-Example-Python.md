​The example below uses the [pyjwt](https://github.com/jpadilla/pyjwt/) library to create and encrypt the token. It is returned as encodedToken. It also builds the login URI to which the user needs to be redirected as loginUri.
​
*Note:* This example was written for ease of understanding, not security. It is not recommended to use the example code without reviewing it against your development security practices.

```python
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
