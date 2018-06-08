## POST v2/clinicians/get-patients
This API let you search the specified patient accounts by filter.  
All parameters are optional.  See [Body Parameters](#params) for details.

### Example:
#### Request
**POST** https://yourservice.sandbox.connectedcare.md/api/v2/clinicians/get-patients

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****
* Authorization: ****

Payload:
```json
{
	"nameFilter": "denis",
	"organizationsIds": [],
	"take": 100
}
```

---
### <a name="params">Body Parameters</a>

<a href="/api/Help/ResourceModel?modelName=PatientsAccountsQuery">PatientsAccountsQuery</a>    <table class="help-page-table">
        <thead>
            <tr><th>Name</th><th>Description</th><th>Type</th></tr>
        </thead>
        <tbody>
                <tr>
                    <td class="parameter-name">IncludeInactive</td>
                    <td class="parameter-documentation">
                        <p>If set to <c>true</c>, then include inactive patients in search.</p>
                    </td>
                    <td class="parameter-type">
                        boolean
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">IncludeNotAuthorized</td>
                    <td class="parameter-documentation">
                        <p>If set to <c>true</c>, then include not authorized patients in search.</p>
                    </td>
                    <td class="parameter-type">
                        boolean
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">NameFilter</td>
                    <td class="parameter-documentation">
                        <p>The filter by patient name.</p>
                    </td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">StartDate</td>
                    <td class="parameter-documentation">
                        <p>The start date to search.</p>
                    </td>
                    <td class="parameter-type">
                        date
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EndDate</td>
                    <td class="parameter-documentation">
                        <p>The end date to search.</p>
                    </td>
                    <td class="parameter-type">
                        date
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">ViewType</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                        <a href="/api/Help/ResourceModel?modelName=ViewType">ViewType</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">ApplyRules</td>
                    <td class="parameter-documentation">
                        <p>If true, result is filtered using visibility rules</p>
                    </td>
                    <td class="parameter-type">
                        boolean
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">ApplyRulesToClinician</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                        globally unique identifier
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EncPeriods</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                                Collection of <a href="/api/Help/ResourceModel?modelName=PeriodQuery">PeriodQuery</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EncStart</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                        date
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EncEnd</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                        date
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EncStatuses</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">Collection of <a href="/api/Help/ResourceModel?modelName=EncounterStatusQuery">EncounterStatusQuery</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Genders</td>
                    <td class="parameter-documentation">
                        <p>Genders to search.</p>
                    </td>
                    <td class="parameter-type">
                                Collection of <a href="/api/Help/ResourceModel?modelName=GenderQuery">GenderQuery</a>
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">GroupsIds</td>
                    <td class="parameter-documentation">
                        <p>Patients groups to search</p>
                    </td>
                    <td class="parameter-type">
                                Collection of integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">NoSubgroupsIds</td>
                    <td class="parameter-documentation">
                        <p></p>
                    </td>
                    <td class="parameter-type">
                                Collection of integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">FamilyGroupId</td>
                    <td class="parameter-documentation">
                        <p>Family group to search (if not null).</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">EthnicityId</td>
                    <td class="parameter-documentation">
                        <p>Ethnicity to search (if not null).</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrganizationsIds</td>
                    <td class="parameter-documentation">
                        <p>Organization to search (if not null).</p>
                    </td>
                    <td class="parameter-type">
                                Collection of integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">LocationsIds</td>
                    <td class="parameter-documentation">
                        <p>Location to search (if not null).</p>
                    </td>
                    <td class="parameter-type">
                                Collection of integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">OrgsWithoutLocIds</td>
                    <td class="parameter-documentation">
                        <p>Organizations where patients do not have locations.</p>
                    </td>
                    <td class="parameter-type">
                                Collection of integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">CountryCode</td>
                    <td class="parameter-documentation">
                        <p>Country in home address to search (if not null)</p>
                    </td>
                    <td class="parameter-type">
                                Collection of string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">RegionCode</td>
                    <td class="parameter-documentation">
                        <p>State (region) in home address to search (if not null)</p>
                    </td>
                    <td class="parameter-type">
                                Collection of string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">City</td>
                    <td class="parameter-documentation">
                        <p>City in home address to search (if not null)</p>
                    </td>
                    <td class="parameter-type">
                        string
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">MinAge</td>
                    <td class="parameter-documentation">
                        <p>Minimum patient age (full years) to search.</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">MaxAge</td>
                    <td class="parameter-documentation">
                        <p>Maximum patient age (full years) to search.</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Subtotals</td>
                    <td class="parameter-documentation">
                        <p>If true, calculate subtotals for different filter categories</p>
                    </td>
                    <td class="parameter-type">
                        boolean
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Skip</td>
                    <td class="parameter-documentation">
                        <p>How many records to skip, when sorting the patient list by Last Name.</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
                <tr>
                    <td class="parameter-name">Take</td>
                    <td class="parameter-documentation">
                        <p>How many records you want returned.</p>
                    </td>
                    <td class="parameter-type">
                        integer
                    </td>
                </tr>
        </tbody>
    </table>

