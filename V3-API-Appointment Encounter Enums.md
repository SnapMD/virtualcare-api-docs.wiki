## Appointment Encounter Enums

### Appointment Status Code

<table cellpadding="1" cellspacing="1" style="width:700px">
	<caption></caption>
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

-----------

### Appointment Type Code


<table cellpadding="1" cellspacing="1" style="width:700px">
	<caption></caption>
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

---------

### Encounter Type Code


<table cellpadding="1" cellspacing="1" style="width:700px">
	<caption></caption>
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
&nbsp;

-------

### Participant Type Code

<table cellpadding="1" cellspacing="1" style="width:700px">
	<caption></caption>
	<tbody>
		<tr>
			<td>None</td>
			<td>0</td>
			<td><em>Undefined</em></td>
		</tr>
		<tr>
			<td>Patient</td>
			<td>1</td>
			<td><em>Patient</em></td>
		</tr>
		<tr>
			<td>Practitioner</td>
			<td>2</td>
			<td><em>Provider (clinician)</em></td>
		</tr>
		<tr>
			<td>RelatedPerson</td>
			<td>3</td>
			<td><em>Other</em></td>
		</tr>
	</tbody>
</table>
&nbsp;

------

### Attendance Code

<table cellpadding="1" cellspacing="1" style="width:700px">
	<caption></caption>
	<tbody>
		<tr>
			<td>Unknown</td>
			<td>0</td>
			<td><em>Undefined</em></td>
		</tr>
		<tr>
			<td>Required</td>
			<td>1</td>
			<td><em>Attendance required</em></td>
		</tr>
		<tr>
			<td>Optional</td>
			<td>2</td>
			<td><em>Attendance is optional</em></td>
		</tr>
		<tr>
			<td>Cancelled</td>
			<td>3</td>
			<td><em>Participating is cancelled</em></td>
		</tr>
	</tbody>
</table>
