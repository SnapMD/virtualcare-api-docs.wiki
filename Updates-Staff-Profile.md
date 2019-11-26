## PUT v2/clinicians/staffprofiles/{userId}

### Request Formats
<pre class="wrapped">
{
  &quot;adminUserID&quot;: 1,
  &quot;staffUserID&quot;: 2,
  &quot;rxntUserName&quot;: &quot;sample string 3&quot;,
  &quot;rxntUserPassword&quot;: &quot;sample string 4&quot;,
  &quot;ehrIntegrationUserName&quot;: &quot;sample string 5&quot;,
  &quot;ehrIntegrationUserId&quot;: &quot;sample string 6&quot;,
  &quot;fname&quot;: &quot;sample string 7&quot;,
  &quot;lname&quot;: &quot;sample string 8&quot;,
  &quot;email&quot;: &quot;sample string 9&quot;,
  &quot;phNumber&quot;: &quot;sample string 10&quot;,
  &quot;cellNumber&quot;: &quot;sample string 11&quot;,
  &quot;textAlerts&quot;: &quot;sample string 12&quot;,
  &quot;imgPath&quot;: &quot;sample string 13&quot;,
  &quot;dob&quot;: &quot;sample string 14&quot;,
  &quot;yearPracticing&quot;: 1,
  &quot;department&quot;: &quot;sample string 15&quot;,
  &quot;medSpeciality&quot;: &quot;sample string 16&quot;,
  &quot;subSpeciality&quot;: &quot;sample string 17&quot;,
  &quot;medLicense&quot;: &quot;sample string 18&quot;,
  &quot;statesLicensed&quot;: &quot;sample string 19&quot;,
  &quot;schmedicine&quot;: &quot;sample string 20&quot;,
  &quot;preMedEducation&quot;: &quot;sample string 21&quot;,
  &quot;internship&quot;: &quot;sample string 22&quot;,
  &quot;residency&quot;: &quot;sample string 23&quot;,
  &quot;bussAddress&quot;: &quot;sample string 24&quot;,
  &quot;bussAddressObject&quot;: {
    &quot;line1&quot;: &quot;sample string 1&quot;,
    &quot;line2&quot;: &quot;sample string 2&quot;,
    &quot;city&quot;: &quot;sample string 3&quot;,
    &quot;state&quot;: &quot;sample string 4&quot;,
    &quot;stateCode&quot;: &quot;sample string 5&quot;,
    &quot;postalCode&quot;: &quot;sample string 6&quot;,
    &quot;country&quot;: &quot;sample string 7&quot;,
    &quot;countryCode&quot;: &quot;sample string 8&quot;,
    &quot;addressText&quot;: &quot;sample string 1, sample string 2, sample string 3, sample string 5 sample string 6, sample string 8&quot;
  },
  &quot;timeZoneID&quot;: 1,
  &quot;gender&quot;: &quot;sample string 25&quot;,
  &quot;yearOfStateRegistration&quot;: &quot;sample string 26&quot;,
  &quot;roles&quot;: &quot;sample string 27&quot;,
  &quot;tags&quot;: &quot;sample string 28&quot;,
  &quot;identifiers&quot;: [
    {
      &quot;identifierUsageCode&quot;: &quot;none&quot;,
      &quot;identifierUsageTitle&quot;: &quot;sample string 1&quot;,
      &quot;identifierTypeCode&quot;: &quot;None&quot;,
      &quot;identifierTypeTitle&quot;: &quot;sample string 2&quot;,
      &quot;namespace&quot;: &quot;sample string 3&quot;,
      &quot;value&quot;: &quot;sample string 4&quot;,
      &quot;effectiveDate&quot;: &quot;2019-11-26T19:47:45.7853619Z&quot;,
      &quot;expiredDate&quot;: &quot;2019-11-26T19:47:45.7853619Z&quot;,
      &quot;assignerOrg&quot;: &quot;sample string 6&quot;,
      &quot;statusCode&quot;: 0,
      &quot;readOnly&quot;: true
    },
    {
      &quot;$ref&quot;: &quot;3&quot;
    }
  ],
  &quot;serviceOrganizations&quot;: [
    {
      &quot;id&quot;: 1,
      &quot;name&quot;: &quot;sample string 2&quot;,
      &quot;locations&quot;: [
        {
          &quot;id&quot;: 1,
          &quot;name&quot;: &quot;sample string 2&quot;
        }
      ]
    }
  ]
}
</pre>

#### Sample Payload with licensed states.

```
{
  "adminUserID": 10662,
  "staffUserID": 13520,
  "rxntUserName": "",
  "rxntUserPassword": "",
  "ehrIntegrationUserName": "",
  "ehrIntegrationUserId": "",
  "fname": "Provider4",
  "lname": "DevTest",
  "email": "provider+test4@snap.md",
  "phNumber": "+1123456",
  "cellNumber": "+1123456",
  "textAlerts": "N",
  "imgPath": "/images/default-user.jpg",
  "dOB": "1970-01-01T00:00:00",
  "yearPracticing": "2000",
  "department": "General",
  "medSpeciality": "None",
  "subSpeciality": "",
  "medLicense": "",
  "statesLicensed": "[{\"countryCode\":\"US\",\"regions\":[{\"regionCode\":\"CA\"},{\"regionCode\":\"AZ\"}]}]",
  "serviceOrganizations": [],
  "schmedicine": "",
  "preMedEducation": "",
  "internship": "",
  "residency": "",
  "bussAddress": "",
  "bussAddressObject": {
    "line1": "123 main st",
    "line2": "",
    "city": "toontown",
    "state": "CA",
    "stateCode": "CA",
    "postalCode": "10000",
    "country": "US",
    "countryCode": "US"
  },
  "timeZoneID": 83,
  "gender": "M",
  "identifiers": [
    {
      "identifierTypeCode": "NPI",
      "value": "",
      "effectiveDate": "2019-11-26T18:49:50.881Z",
      "statusCode": 1
    },
    {
      "identifierTypeCode": "TAX",
      "value": "",
      "effectiveDate": "2019-11-26T18:49:50.881Z",
      "statusCode": 1
    }
  ]
}
```