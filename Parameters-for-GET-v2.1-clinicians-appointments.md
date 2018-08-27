### new parameter **ExcludeTotalCount=fals**, if total count is not needed

<table class="help-page-table">
<thead>
    <tr><th>Name</th><th>Description</th><th>Type</th><th>Additional information</th></tr>
</thead>
<tbody>
        <tr>
            <td class="parameter-name">AppointmentTypeCodes</td>
            <td class="parameter-documentation">
                <p>The appointment type codes to be searched.</p>
            </td>
            <td class="parameter-type">
                        Collection of <a href="AppointmentTypeCode">AppointmentTypeCode</a>
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">AppointmentStatusCodes</td>
            <td class="parameter-documentation">
                <p>The appointment status codes to be searched.</p>
            </td>
            <td class="parameter-type">
                        Collection of <a href="AppointmentStatusCode">AppointmentStatusCode</a>
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">PatientUserId</td>
            <td class="parameter-documentation">
                <p>The patient user identifier.  Filters patient appointments.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">PatientIds</td>
            <td class="parameter-documentation">
                <p>Patient Identifiers, Filter for searching appointments for list of patients.</p>
            </td>
            <td class="parameter-type">
                        Collection of integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">IncludePatientDependents</td>
            <td class="parameter-documentation">
                <p>Flag indicates search should include patient dependents or not.</p>
            </td>
            <td class="parameter-type">
                boolean
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">IncludePatientCoUsers</td>
            <td class="parameter-documentation">
                <p>Flag indicates search should include patient co-users or not.</p>
            </td>
            <td class="parameter-type">
                boolean
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">Skip</td>
            <td class="parameter-documentation">
                <p>Records to skip.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">Take</td>
            <td class="parameter-documentation">
                <p>Records to take.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">ClinicianIds</td>
            <td class="parameter-documentation">
                <p>Gets or sets the clinician ids.</p>
            </td>
            <td class="parameter-type">
                        Collection of integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">CaregiversIds</td>
            <td class="parameter-documentation">
                <p>Caregivers user ids for filtering.</p>
            </td>
            <td class="parameter-type">
                        Collection of integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">Groups</td>
            <td class="parameter-documentation">
                <p>Gets or sets the groups.</p>
            </td>
            <td class="parameter-type">
                        Collection of globally unique identifier
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">StartDate</td>
            <td class="parameter-documentation">
                <p>Gets or sets the start date.</p>
            </td>
            <td class="parameter-type">
                date
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">EndDate</td>
            <td class="parameter-documentation">
                <p>Gets or sets the end date.</p>
            </td>
            <td class="parameter-type">
                date
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">ExcludeTotalCount</td>
            <td class="parameter-documentation">
                <p>Excludes total count</p>
            </td>
            <td class="parameter-type">
                boolean
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
</tbody>
</table>
