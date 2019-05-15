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

### _The following appointment and scheduling endpoints are deprecated.  If you are currently using these endpoints, please update to the newest version:_

* v2.1/clinicians/appointments
* v2.1/clinicians/appointments/{appointmentId}
* v2.1/patients/appointments
* v2.1/patients/appointments/{appointmentId}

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

# DEPRECATED BELOW? --- 


### Creating and Managing Appointments

1. Use __*GET* v2.1/clinicians/appointments__ to get a list of all appointments. This will ensure that a specific appointment hasn't already been made. This step may be skipped if one is certain an appointment is new, but is a good double-check to make.
2. Use __*POST* v2.1/clinicians/appointments__ to create a new appointment, and note the appointment ID returned.
3. Use __*PUT* v2.1/clinicians/appointments/{appointmentId}__ to set and modify the appointment details.
4. Use __*DELETE* v2.1/clinicians/appointments/{appointmentId}__ to delete an appointment from the system.

The same logic can be used for the equivalent patient endpoints:
1. __v2.1/patients/appointments__ (and alias __v2.1/patients/scheduled-appointments__)
2. __v2.1/patients/appointments/{appointmentId}__

# DEPRECATED ABOVE?# -------------

The difference between these endpoints is that physicians have permission to access and modify more information than patients.

The endpoint __*GET* v2.1/patients/filtered-appointments__ can be used to get appointments filtered by a set of search criteria, and it is not inherently specific to patients or physicians.

### On Demand Appointments

Some hospitals have the ability to schedule on-demand appointments. The ability must be enabled for a hospital in order for appointments to be demanded. Use __*GET* v2.1/patients/ondemand/availability__ to determine whether or not a hospital has this capability.

### Self Scheduling

Use __*GET*__ with the following endpoints to identify clinicians with which self-scheduled appointments are allowed.

1. __v2.1/patients/appointments/self-scheduling/clinicians__
2. __v2.1/patients/appointments/self-scheduling/clinicians/{userId}__