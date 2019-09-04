### _Upcoming_

We have added Consultation Fee Webhook feature. Before a consultation payment event occurs, we will  make a request to the registered url.

Please provide the Consultation Fee Webhook secret and callback url in the Help Desk.


Secret is mandatory field. When we do a callback we provide a hash value of {secret}{requestbody}{timestamp} so you can validate the callback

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

_Request body of the received callback as HTTPPOST_ request callback content
```
{
    "PatientId": 4697,
    "ServiceTypeId": 2321,
    "ServiceDescription": "On-Demand Callback",
    "AppointmentTypeCode": 2,
    "ServiceKindCode": 2,
    "UserEventTypeCode": 5,
    "EventName": "ConsultationOption.Fee",
    "EventTime": "2019-09-03T23:44:04.5130577Z",
    "HospitalId": 126,
    "ActingUserId": 1942,
    "EventId": "782cb598-606b-408b-a4f3-aa8131fac3cc"
}
```

The same hash mechanism used for preparing the request should be used for the response.

_Sample response of callback_
```
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
client-hash: Ce6MN7cwxZviUDmQR9mEEGzYkGBYXeAAv/VF3r0xh1w=
timestamp: 2019-09-03T23:44:04.844Z
Content-Length: 109
ETag: W/"6d-WG3TIMIi6XtHLSQG5EH3OhqW9+Y"
Date: Tue, 03 Sep 2019 23:44:04 GMT
Connection: keep-alive

{"HospitalId":126,"PatientId":4697,"ConsultFee":52.5,"Success":true,"Message":"def message for qa1/emerald"}
```

_Sample C# webhook implementation_
```
        [HttpPost]
        [Route("consultation-options-requests/{host}/{hospital}")]
        public IHttpActionResult GetConsultationOptions(string host, string hospital,
            [FromUri] string k = null, [FromUri] decimal? f = null, [FromUri] string m = null)
        {
            var req = Request.Content.ReadAsStringAsync().Result;

            var log = new SnapNotificationLog
            {
                Host = host,
                HospitalName = hospital,
                Headers = Request.Headers.ToString(),
                Payload = req,
                Result = "{}",
                StatusCode = 200,
            };

            var response = new HttpResponseMessage(HttpStatusCode.OK);
            var op = new ConsultationOptions
            {
                ConsultFee = f ?? 10.00m,
                Message = m ?? "defualt fee from idsvc",
            };
            var opJson = "";
            if (req == null)
            {
                log.Result = "NULL payload";
                log.StatusCode = 400;
            }
            else
            {
                var key = k ?? _secret;
                var timeStamp = Request.Headers.GetValues("timestamp").FirstOrDefault();
                var hash1 = Request.Headers.GetValues("client-hash").FirstOrDefault();
                var hash2 = $"{key}{req}{timeStamp}".SHA256Hash();

                var jObject = JObject.Parse(req);

                if (jObject != null && int.TryParse((string)jObject["HospitalId"], out int hospitalId))
                    log.HospitalId = hospitalId;

                if (!string.Equals(hash1, hash2))
                {
                    log.Result = $"hash mismatched, key:{key}, hash1:{hash1}, hash2:{hash2}";
                    log.StatusCode = 401;
                }
                else
                {
                    if (jObject != null && int.TryParse((string)jObject["PatientId"], out int patientId))
                        op.PatientId = patientId;
                    opJson = JsonConvert.SerializeObject(op);
                    log.Result = opJson;
                    //prepare response headers
                    var now = DateTime.UtcNow.ToString();
                    var responseHase = $"{key}{opJson}{now}".SHA256Hash();
                    response.Headers.Add("timestamp", now);
                    response.Headers.Add("client-hash", responseHase);
                    response.Content = new StringContent(opJson, Encoding.UTF8, "application/json"); ;
                }


            }

            WriteNotificationLog(log);

            switch (log.StatusCode)
            {
                case 400:
                    return BadRequest();
                case 401:
                    return Unauthorized();
                default:
                    return ResponseMessage(response);
            }
        }
```