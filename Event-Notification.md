We have added an Event Notification feature.  When a patient queue event occurs, we do a callback on the provided client callback url. 

##### Patient Queue Events (EventName):
1. PatientQueuePatientWaitingroomEnter
2. PatientQueueConsultationStart
3. PatientQueueConsultationEnd
4. PatientQueuePatientRemovedByProvider
5. PatientQueuePatientDismissed
6. PatientQueueConsultationDropped
---
Provide secret and callback url in the Help Desk 
![Secret-Callback.png](Secret-Callback.png)

Secret is mandatory field. When we do a callback we provide a hash value of {secret}{responsebody}{timestamp} so you can validate the callback

We add the following two headers in request

```
var hash = $"{subscriber.Secret}{body}{currentTime}".SHA256Hash();`
content.Headers.Add("client-hash", hash);`
content.Headers.Add("timestamp", currentTime.ToString());`
```

Once you receive the callback you can validate the request like the following
```
var hash1 = Request.Headers.GetValues("client-hash").FirstOrDefault();
var timeStamp = Request.Headers.GetValues("timestamp").FirstOrDefault();

var hash2 = $"{_secret}{req}{timeStamp}".SHA256Hash();
if (!string.Equals(hash1, hash2))	
	return Unauthorized();
```

_Request body of the received callback as HTTPPOST_
```
{
 "ConsultationId" : 41005,
 "HospitalId": 174,
 "EventName" : "PatientQueuePatientWaitingroomEnter"
}
```

From the request body you get the consultationId. Now you can make a call to HTTPGET - {ApiBaseUrl}/api/v3/admin/consultations/{consultationId} to get the consultation details. 

##### _Example code calling HTTPGET - {ApiBaseUrl}/api/v3/admin/consultations/{consultationId}_
```
private async Task<IHttpActionResult> GetConsultationId(int consultationId)
{
    var adminToken = await SsoController.GetAdminToken(_snapSite);

    using (var wc = new WebClient())
    {
        wc.Headers[HttpRequestHeader.ContentType] = "application/json; charset=utf-8";
        wc.Headers.Add("X-Developer-Id", _snapSite.ApiId);
        wc.Headers.Add("X-Api-Key", _snapSite.ApiKey);
        wc.Headers.Add("Authorization", $"Bearer {adminToken.access_token}");
        var getConsultationApiUrl = $"{_snapSite.BaseUrl}/api/v3/admin/consultations/{consultationId}";
        var result = await wc.DownloadStringTaskAsync(getConsultationApiUrl);
        //...
        //...
        //... code elided. result will have the consultation details 
        //...
    }
}
```

##### _Example response of HTTPGET - {ApiBaseUrl}/api/v3/admin/consultations/{consultationId}_
```
{                           
   "consultationId" : 41005,
   "assignedDoctorId" : 123,
   "patientId" : 25494,
   "patient" : {
            "id" : 25494,
            "name" : "Patient 174 SSO",
            "primaryPhysician" : "dr. joe",
            "address" : "address goes here",
            "city" : "city name",
            "zipCode" : "zipCode",
            "gender" : "M",
            "dob" : "date goes here"
            },
   "isNoCharge" : "Y",
   "primaryConsern" : "cold",
   "secondaryConsern" : "allergy",
   "note" : "consultation note goes here",
   "doctorName" : "dr joe"
}
```

_Note : When patient enters to waiting room from onDemand consultation, doctor information is unknown during that time. Hence doctor related properties will be missing or null from above json_

Sample code for client (reference - IdentityServer)
![Sample - IdentityServer](Sample-1.png)

In identityserver we have added HTTPGET method https://snapmd-sso.azurewebsites.net/api/inbound to verify the callback details. In this method we do additional call to get consultation details

![sample -postman](Sample-2.png)

Client can make additional call to get profile details


