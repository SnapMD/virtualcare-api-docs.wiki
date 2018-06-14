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

<h3>Response Formats</h3>

<div>
<h4 class="sample-header">application/json, text/json</h4>
<div class="sample-content">
<span><b>Sample:</b></span>
<pre class="wrapped">
{
  &quot;data&quot;: [
    {
      &quot;$id&quot;: &quot;2&quot;,
      &quot;patientId&quot;: 1,
      &quot;person&quot;: {
        &quot;$id&quot;: &quot;3&quot;,
        &quot;id&quot;: &quot;20158dba-13ce-476b-b1e6-d028edf301d2&quot;,
        &quot;name&quot;: {
          &quot;$id&quot;: &quot;4&quot;,
          &quot;given&quot;: &quot;sample string 1&quot;,
          &quot;prefix&quot;: &quot;sample string 2&quot;,
          &quot;suffix&quot;: &quot;sample string 3&quot;,
          &quot;text&quot;: &quot;sample string 4&quot;,
          &quot;family&quot;: &quot;sample string 5&quot;
        },
        &quot;photoUrl&quot;: &quot;sample string 2&quot;,
        &quot;providerId&quot;: 3,
        &quot;statusCode&quot;: 0,
        &quot;contactTypeCode&quot;: 0,
        &quot;phones&quot;: [
          {
            &quot;$id&quot;: &quot;5&quot;,
            &quot;id&quot;: &quot;e85bd8cd-2b94-45cb-b6c6-920e2768c7a6&quot;,
            &quot;use&quot;: &quot;sample string 2&quot;,
            &quot;value&quot;: &quot;sample string 3&quot;
          },
          {
            &quot;$ref&quot;: &quot;5&quot;
          }
        ]
      },
      &quot;providerId&quot;: 2,
      &quot;gender&quot;: &quot;sample string 3&quot;,
      &quot;email&quot;: &quot;sample string 4&quot;,
      &quot;ageString&quot;: &quot;sample string 5&quot;,
      &quot;address&quot;: {
        &quot;$id&quot;: &quot;6&quot;,
        &quot;line1&quot;: &quot;sample string 1&quot;,
        &quot;line2&quot;: &quot;sample string 2&quot;,
        &quot;city&quot;: &quot;sample string 3&quot;,
        &quot;state&quot;: &quot;sample string 4&quot;,
        &quot;stateCode&quot;: &quot;sample string 5&quot;,
        &quot;postalCode&quot;: &quot;sample string 6&quot;,
        &quot;country&quot;: &quot;sample string 7&quot;,
        &quot;countryCode&quot;: &quot;sample string 8&quot;,
        &quot;addressText&quot;: &quot;sample string 9&quot;
      },
      &quot;isInvisible&quot;: true
    },
    {
      &quot;$ref&quot;: &quot;2&quot;
    }
  ],
  &quot;message&quot;: &quot;sample string 1&quot;,
  &quot;total&quot;: 1
}
</pre>
</div>
