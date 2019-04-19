`https://{your-snapmd-domain}/patient.access?jwt=JWT_TOKEN&op=SECURED_SESSION_OPTION&language=[en|en-GB|es|es-MX]`

### Secured Session Option `op`
1. You will need a secret key for AES encryption. The key size must be 16bytes. 
2. This value should be shared with SnapMD to be updated in `SSO Session Option Secret` field for your account.
3. While creating JWT token you will have generate a 16-byte unique value to pass JTI.

For example:
```
protected virtual List CreateClaims(string name, string email, Guid? jti = null)
{
   var claims = new List()
   //// code elided
   claims.Add(new Claim("jti", $"{jti}"));
		
   //// code elided
  return claims;
}
```

4. JTI should be UUID value. It will be used as IV for encryption.
5. The custom consultation fee will be in a JSON to be encrypted.  e.g. `{"fee": 123}`
6. Use the JTI UUID as IV bytes.  If you are using C#, make sure you don't use Guid.ToByteArray() function since it changes the byte array in different from the string representation of guid.  You can do the following for converting guid to byte array

```
Guid.NewGuid().HexStringToBytes()

public static byte[] HexStringToBytes(this string hexString, bool isLower = false)
{
	var hexstr = isLower ? hexString : hexString.ToLower();
	var strLen = hexstr.Length;
	var bytes = new byte[strLen / 2];
	for (var i = 0; i < strLen; i += 2)
	{
		bytes[i / 2] = (byte)((HexToInt(hexstr[i]) << 4) + HexToInt(hexstr[i + 1]));
	}
	return bytes;
}

public static byte[] HexStringToBytes(this Guid g)
{
	return HexStringToBytes(g.ToString("N"), true);
}

private static int HexToInt(char hexChar)
{
	return hexChar < 'a' ? (hexChar - '0') : 10 + (hexChar - 'a');
}
```

7. Use AES-128-CBC encryption to encrypt the option JSON

_C# example_
```
var iv = Guid.NewGuid() ; /// note IV should be included in JTI claim as part of JWT
var password = "TextSizeMustBe16";
var option = JsonConvert.SerializeObject(new { fee = 20 });
var encryptedFields = Encrypt($"{option}", password, iv.HexStringToBytes());

public static string Encrypt(string input, string key, byte[] iv)
{
	if (string.IsNullOrEmpty(input))
		throw new ArgumentException("input");

	if (string.IsNullOrEmpty(key))
		throw new ArgumentException("password");

	if (iv == null || iv.Length != 16)
		throw new ArgumentException("invalid iv");

	var bytes = Encoding.UTF8.GetBytes(input);            
	using (var aes = Aes.Create())
	{                
		using (var enc = aes.CreateEncryptor(Encoding.UTF8.GetBytes(key), iv))
		{
			var output = enc.TransformFinalBlock(bytes, 0, bytes.Length);
			return Convert.ToBase64String(output);
		}
	}
}
``` 
  
_Node example_
```
const aesjs = require('aes-js')
var crypto = require('crypto');


let secret = 'TextSizeMustBe16'
let jti = uuid('binary') 


var encrypt = function (key, iv, data) {
	var cipher = crypto.createCipheriv('aes-128-cbc', key, iv); 
	var crypted = cipher.update(data, 'utf8', 'base64');
	crypted += cipher.final('base64');
	return crypted;
};

let option = {fee : 20}
let textBytes = aesjs.utils.utf8.toBytes(JSON.stringify(option));

let encFields = encrypt(secret, Buffer.from(jti), textBytes)
```

8. Pass encrypted json as "op" query parameter in the SSO redirect URL.  e.g. https://mycompany.connectedcare.md/patient.access?jwt=JWT_TOKEN&op=SecOpBase64&language=es

### Language Option `language`
Currently supported values: [en|en-GB|es|es-MX]