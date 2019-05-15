## Find Availability Block for Appointment
    GET v3/admin/appointments/find-block

Returns a list of availability blocks suitable for scheduling appointment by provider at specified time.

### Permissions

Hospital staff should have one of the following role functions:

* Manage_Staff_Appointments
* Manage_Own_Appointments
* Manage_Staff_Availability
* Manage_Own_Availability

`Manage_Own_Appointments` and `Manage_Own_Availability` allow to search only for yourself. Anyway, only user's hospital availability blocks are visible.

### Query string parameters

<table style="text-align: left">
<tr><th>name</th><th>type</th><th>description</th><th>value</th></tr>
<tr><td>clinicianId</td><td>int?</td><td>Provider (clinician) `userId` for which the block is searched.</td><td>Default - current user.</td></tr>
<tr><td>startTime</td><td rowspan="2">DateTime</td><td rowspan="2">Appointment start/end time in current user time zone.</td><td></td></tr>
<tr><td>endTime</td></tr>
</table>

### Result

When HTTP code is 200, result contains a list of availability blocks, suitable for scheduling the appointment. Depending on a result code, list may contain zero, one or multiple blocks, and those blocks may require to be extended. 

In case of error, method returns HTTP code 400 with detailed message in the body.

Here is a structure of valid response:

<table style="text-align: left">
<tr><th>name</th><th>type</th><th>description</th><th>value</th></tr>
<tr><td>responseCode</td><td>int</td><td>Result of the search.</td><td>See below.</td></tr>
<tr><td>avBlocks</td><td>array</td><td>List of availability blocks found.</td><td></td></tr>
<tr><td>avBlocks[].id</td><td>Guid</td><td>Id of the block.</td><td></td></tr>
<tr><td>avBlocks[].startTime</td><td rowspan="2">DateTime</td><td rowspan="2">Start and end time of the block in current user time zone.</td><td></td></tr>
<tr><td>avBlocks[].endTime</td></tr>
</table>

Possible response codes are:

<table style="text-align: left">
<tr><th>name</th><th>code</th><th>description</td></tr>
<tr><td>Complete</td><td>1</td><td>Suitable block is found which completely covers appointment</td></tr>
<tr><td>Partial</td><td>2</td><td>Suitable partially overlapping block is found. Needs to be extended.</td></tr>
<tr><td>CanCreate</td><td>3</td><td>Block is not found, but can be created in free space</td></tr>
<tr><td>CreateNotPermitted</td><td>-1</td><td>Block is not found and creation is not permitted by configuration</td></tr>
<tr><td>PartialNotPermitted</td><td>-2</td><td>There is partially overlapping block with suitable permissions, but its use is not permitted</td></tr>
<tr><td>UnavailabilityBlock</td><td>-3</td><td>There is unavailability block in specified time range</td></tr>
<tr><td>ConflictingPermissions</td><td>-4</td><td>There is block with conflicting permissions in specified time range</td></tr>
</table>

### Sample request

    GET /api/v3/admin/appointments/find-block?startTime=2019-02-06T09:59:00Z&endTime=2019-02-06T10:30:00Z&clinicianId=6653

### Sample response

    {
        "responseCode": 1,
        "avBlocks": [
            {
                "id": "ed7f12fb-866a-42da-945d-686e2f064872",
                "startTime": "2019-02-06T09:00:00Z",
                "endTime": "2019-02-06T10:50:00Z"
            }
        ]
    }