<p>Possible enumeration values:</p>

<table class="help-page-table">
    <thead>
        <tr><th>Name</th><th>Value</th><th>Description</th></tr>
    </thead>
    <tbody>
            <tr>
                <td class="enum-name"><b>NotSpecified</b></td>
                <td class="enum-value">
                    <p>0</p>
                </td>
                <td class="enum-description">
                    <p>The variable has not been initialized.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>Scheduled</b></td>
                <td class="enum-value">
                    <p>1</p>
                </td>
                <td class="enum-description">
                    <p>A future appointment.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>Waiting</b></td>
                <td class="enum-value">
                    <p>2</p>
                </td>
                <td class="enum-description">
                    <p>The patient for this appointment arrived to the clinic.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>CancelledByPatient</b></td>
                <td class="enum-value">
                    <p>3</p>
                </td>
                <td class="enum-description">
                    <p>The patient cancelled the appointment.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>CancelledByProvider</b></td>
                <td class="enum-value">
                    <p>4</p>
                </td>
                <td class="enum-description">
                    <p>The appointment was cancelled by the Provider.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>Fulfilled</b></td>
                <td class="enum-value">
                    <p>5</p>
                </td>
                <td class="enum-description">
                    <p>The event which the appointment represented has been initialized and the appointment is therefore fulfilled.</p>
                </td>
            </tr>
            <tr>
                <td class="enum-name"><b>Transferred</b></td>
                <td class="enum-value">
                    <p>6</p>
                </td>
                <td class="enum-description">
                    <p>The patient was transferred to a different doctor.</p>
                </td>
            </tr>
    </tbody>
</table>
