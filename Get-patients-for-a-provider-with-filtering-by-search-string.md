<h1>GET v2.1/providers/{hospitalId}/patients?caregiver={caregiver}&amp;clinician={clinician}&amp;highlightedPatientId={highlightedPatientId}&amp;search={search}&amp;take={take}&amp;skip={skip}&amp;onlyWithEmail={onlyWithEmail}&amp;groupsIds[0]={groupsIds[0]}&amp;groupsIds[1]={groupsIds[1]}</h1>
<div>
<p>Get patients for a provider with filtering by search string.</p>

<h2>Request Information</h2>

<h3>URI Parameters</h3>
<table class="help-page-table">
<thead>
    <tr><th>Name</th><th>Description</th><th>Type</th><th>Additional information</th></tr>
</thead>
<tbody>
        <tr>
            <td class="parameter-name">hospitalId</td>
            <td class="parameter-documentation">
                <p>The hospital identifier.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                        <p>Required</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">caregiver</td>
            <td class="parameter-documentation">
                <p>The PersonId of caregiver used as a filter parameter for visibility rules</p>
            </td>
            <td class="parameter-type">
                globally unique identifier
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">clinician</td>
            <td class="parameter-documentation">
                <p>The PersonId of clinician used as a filter parameter for visibility rules</p>
            </td>
            <td class="parameter-type">
                globally unique identifier
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">highlightedPatientId</td>
            <td class="parameter-documentation">
                <p>PatientId of the patient to move to the top of the list.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">search</td>
            <td class="parameter-documentation">
                <p>The search string as filter.</p>
            </td>
            <td class="parameter-type">
                string
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">take</td>
            <td class="parameter-documentation">
                <p>How many records you want returned.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                        <p>Default value is 50</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">skip</td>
            <td class="parameter-documentation">
                <p>How many records to skip, when sorting the patient list by Last Name.</p>
            </td>
            <td class="parameter-type">
                integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">onlyWithEmail</td>
            <td class="parameter-documentation">
                <p></p>
            </td>
            <td class="parameter-type">
                boolean
            </td>
            <td class="parameter-annotations">
                        <p>Default value is False</p>
            </td>
        </tr>
        <tr>
            <td class="parameter-name">groupsIds</td>
            <td class="parameter-documentation">
                <p></p>
            </td>
            <td class="parameter-type">
                        Collection of integer
            </td>
            <td class="parameter-annotations">
                    <p>None.</p>
            </td>
        </tr>
</tbody>
</table>
