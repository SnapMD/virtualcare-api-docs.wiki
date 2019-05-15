# Appointments and Scheduling

## Purpose

The Appointments and Scheduling API works with appointments, which are blocks of time that are available for encounters between patients and medical staff. This API is meant to be used exclusively for scheduling, not for getting information about what happened in those blocks of time.

## Endpoint List

* v2/clinicians/appointment-optimization-types
* v2/clinicians/appointment-optimization-types/{code}
* v2.1/appointments/{appointmentId}/dismiss
* v2.1/clinician/appointments/{appointmentId}/flag
* v2.1/clinicians/availability-block-rules/{ruleId}/availability-blocks
* v2.1/clinicians/availability-blocks
* v2.1/clinicians/availability-blocks/{availabilityBlockId}
* v2.1/clinicians/availability-blocks/{availabilityBlockId}/rule/{availabilityBlockRuleId}
* v2.1/clinicians/availability-blocks/coverage
* v2.1/patients/appointments/notify
* v2.1/patients/appointments/self-scheduling/clinicians
* v2.1/patients/appointments/self-scheduling/clinicians/{userId}
* v2.1/patients/filtered-appointments
* v2.1/patients/ondemand/availability
* v2.1/patients/scheduled-appointments
* v3/admin/appointments
* v3/admin/appointments/{appointmentId:guid}
* v3/patients/appointments
* v3/patients/appointments/{appointmentId:guid}
* v3/admin/appointments/find-block

### _The following appointment and scheduling endpoints are deprecated.  If you are currently using these endpoints, please update to the newest version:_

* v2.1/clinicians/appointments
* v2.1/clinicians/appointments/{appointmentId:guid}
* v2.1/patients/appointments
* v2.1/patients/appointments/{appointmentId:guid}

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Appointment Optimization Types

The following endpoints will be used in the future to handle overlapping appointments. Their structures may also be changed. Optimizations codes will allow purposeful double-booking of appointments for certain providers, since not all scheduled appointments are attended.

1. __v2/clinicians/appointment-optimization-types__
2. __v2/clinicians/appointment-optimization-types/{code}__

### Appointment Tracking

1. Use __*POST* v2.1/appointments/{appointmentId}/dismiss__ to dismiss an appointment, usually one that was canceled.
2. Use __*PUT* v2.1/clinician/appointments/{appointmentId}/flag__ to add a flag to an appointment. This doesn't necessarily mean something went wrong with an appointment; it can also be used for categorization.
3. Use __*POST* v2.1/patients/appointments/notify__ to send an email which notifies patients of an upcoming appointment.

### Availability Blocks

Availability blocks are stretches of time in which appointments can be scheduled. They operate using rules to ensure that they do not conflict with each other.

1. Use __*GET*__ or __*POST* v2.1/clinicians/availability-blocks__ to get or create the blocks currently available for scheduling.
2. Use __*DELETE*, *GET*__, or __*PUT* v2.1/clinicians/availability-blocks/{availabilityBlockId}__ to remove, access, or modify an availability block by its ID.
3. Use __*GET* v2.1/clinicians/availability-blocks/coverage__ to return the frames of time that availability blocks cover.


1. Use __*DELETE* v2.1/clinicians/availability-blocks/{availabilityBlockId}/rule/{availabilityBlockRuleId}__ to delete an availability block rule, and all blocks that contain that rule.
2. Use __*GET* v2.1/clinicians/availability-block-rules/{ruleId}/availability-blocks__ to get all availability blocks which contain a particular availability block rule.

### Creating and Managing Appointments

1.  Use __*GET* v3/admin/appointments/{appointmentId:guid}__ to [get appointments by 'appointmentId'](https://github.com/SnapMD/virtualcare-api-docs/wiki/V3-API-Get-Appointment-By-ID#get-appointment-by-id).
2.  Use __*POST* v3/admin/appointments__ to [create a new appointment](https://github.com/SnapMD/virtualcare-api-docs/wiki/V3-API-Create_Update-Appointment#createupdate-appointment) (note the appointmentId returned).
3.  Use __*PUT* v3/admin/appointments{appointmentId:guid}__ to [update an existing appointment](https://github.com/SnapMD/virtualcare-api-docs/wiki/V3-API-Create_Update-Appointment#createupdate-appointment).
4.  Use __*DELETE* v3/admin/appointments{appointmentId:guid}__ to [cancel an existing appointment](https://github.com/SnapMD/virtualcare-api-docs/wiki/V3-API-Delete-Appointment#delete-appointment).
    
The same logic can be used for the equivalent patient endpoints:
1. __v3/patients/appointments__
2. __v3/patients/appointments/{appointmentId:guid}__

The difference between these endpoints is that physicians have permission to access and modify more information than patients.

The endpoint __*GET* v2.1/patients/filtered-appointments__ can be used to get appointments filtered by a set of search criteria, and it is not inherently specific to patients or physicians.

### On Demand Appointments

Some hospitals have the ability to schedule on-demand appointments. The ability must be enabled for a hospital in order for appointments to be demanded. Use __*GET* v2.1/patients/ondemand/availability__ to determine whether or not a hospital has this capability.

### Self Scheduling

Use __*GET*__ with the following endpoints to identify clinicians with which self-scheduled appointments are allowed.

1. __v2.1/patients/appointments/self-scheduling/clinicians__
2. __v2.1/patients/appointments/self-scheduling/clinicians/{userId}__