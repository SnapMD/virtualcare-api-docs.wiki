# v3 Appointments API

## Purpose

New v3 API methods are similar to previous (v2, v2.1) API, but are more efficient and have some differences in parameters/results.

##### Note:  _v3/admin/_ and _v3/patients/_ URLs are equivalent, except former are intended for use by hospital staff, while latter are for patients.

-----------

## Get Filtered Appointment List

`GET v3/admin/appointments`

`GET v3/patients/appointments`

Returns a list of all appointments satisfying a filter.

------------

## Get Appointment By ID

`GET v3/admin/appointments/{appointmentId:guid}`

`GET v3/patients/appointments/{appointmentId:guid}`

Returns an appointment by appointmentId.

------------

## Create/Update Appointment
`POST v3/admin/appointments`

`POST v3/patients/appointments`

`PUT v3/admin/appointments/{appointmentId:guid}`

`PUT v3/patients/appointments/{appointmentId:guid}`

Creates (POST) new or updates (PUT) existing appointment.

[Appointment creation / update request model (payload)](https://snap.sandbox.connectedcare.md/api/Help/ResourceModel?modelName=AppointmentApiRequest)

------------

## Cancel/Delete Appointment

`DELETE v3/admin/appointments/{appointmentId:guid}`

`DELETE v3/patients/appointments/{appointmentId:guid}`

Cancels existing appointment.

------------

## Find Availability Block for Appointment

`GET v3/admin/appointments/find-block`

Returns a list of availability blocks suitable for scheduling appointment by provider at specified time.

------------
