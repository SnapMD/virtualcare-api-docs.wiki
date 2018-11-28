<table border="1" cellpadding="1" cellspacing="1" style="width:700px">
	<caption>AppointmentStatusCode</caption>
	<tbody>
		<tr>
			<td>None</td>
			<td>0</td>
			<td>Undefined</td>
		</tr>
		<tr>
			<td>Scheduled</td>
			<td>1</td>
			<td>A future appointment.</td>
		</tr>
		<tr>
			<td>Waiting</td>
			<td>2</td>
			<td>The patient for this appointment arrived to the clinic.</td>
		</tr>
		<tr>
			<td>CancelledByPatient</td>
			<td>3</td>
			<td>The patient cancelled the appointment.</td>
		</tr>
		<tr>
			<td>CancelledByProvider</td>
			<td>4</td>
			<td>The appointment was cancelled by the Provider.</td>
		</tr>
		<tr>
			<td>Fulfilled</td>
			<td>5</td>
			<td>The event which the appointment represented has been initialized and the appointment is therefore fulfilled.</td>
		</tr>
		<tr>
			<td>Transferred</td>
			<td>6</td>
			<td>The patient was transferred to a different doctor.</td>
		</tr>
	</tbody>
</table>
&nbsp;

<table border="1" cellpadding="1" cellspacing="1" style="width:700px">
	<caption>AppointmentTypeCode</caption>
	<tbody>
		<tr>
			<td>None</td>
			<td>0</td>
			<td><em>Undefined</em></td>
		</tr>
		<tr>
			<td>ClinicianScheduled</td>
			<td>1</td>
			<td><em>Clinician scheduled.</em></td>
		</tr>
		<tr>
			<td>OnDemand</td>
			<td>2</td>
			<td><em>Appointments on-demand.</em></td>
		</tr>
		<tr>
			<td>PatientScheduled</td>
			<td>3</td>
			<td><em>Patient self-scheduled.</em></td>
		</tr>
		<tr>
			<td>DocumentEncounter</td>
			<td>4</td>
			<td><em>Appointment for document encounter</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

<table border="1" cellpadding="1" cellspacing="1" style="width:700px">
	<caption>EncounterTypeCode</caption>
	<tbody>
		<tr>
			<td>None</td>
			<td>0</td>
			<td><em>Undefined</em></td>
		</tr>
		<tr>
			<td>Text</td>
			<td>1</td>
			<td><em>Text&nbsp;encounter</em></td>
		</tr>
		<tr>
			<td>Phone</td>
			<td>2</td>
			<td><em>Phone&nbsp;encounter</em></td>
		</tr>
		<tr>
			<td>Video</td>
			<td>3</td>
			<td><em>Video&nbsp;encounter</em></td>
		</tr>
		<tr>
			<td>InPerson</td>
			<td>4</td>
			<td><em>In person encounter</em></td>
		</tr>
	</tbody>
</table>
