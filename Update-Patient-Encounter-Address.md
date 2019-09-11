### Update encounter address and encounter location in patient profile

PUT api/v2.1/patients/encounter/address?patientId={patientId}&addressText={addressText}&country={country}&region={region}
    <h4>URI Parameters</h4>
        <table class="help-page-table">
        <thead>
            <tr><th>Name</th><th>Description</th><th>Type</th><th>Additional information</th></tr>
        </thead>
        <tbody>
                <tr>
                    <td class="parameter-name">patientId</td>
                    <td class="parameter-documentation">
                        <p>Patient ID of a patient to set encounter address. 
                 Patient should be authorized dependent of current user.
                 If null, current user&#39;s encounter address is set.</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                    <td class="parameter-annotations">
                                <p>Required</p>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">addressText</td>
                    <td class="parameter-documentation">
                        <p>Address in free text form.</p>
                    </td>
                    <td class="parameter-type">
                        string
                    </td>
                    <td class="parameter-annotations">
                            <p>None.</p>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">country</td>
                    <td class="parameter-documentation">
                        <p>Country name or code. If this parameter is not null, addressText should not contain country</p>
                    </td>
                    <td class="parameter-type">
                        string
                    </td>
                    <td class="parameter-annotations">
                            <p>None.</p>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">region</td>
                    <td class="parameter-documentation">
                        <p>Region (state) name or code. If this parameter is not null, addressText should not contain region</p>
                    </td>
                    <td class="parameter-type">
                        string
                    </td>
                    <td class="parameter-annotations">
                            <p>None.</p>
                    </td>
                </tr>
        </tbody>
    </table>

Sample Request

```
PUT https://emerald.sandbox.connectedcare.md/api/v2.1/patients/encounter/address?patientId=532&country=US&region=CA
```
