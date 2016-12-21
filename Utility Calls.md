# Utility Calls

## Purpose

The Utility Calls API handles internal calls that are useful for managing settings. These settings include the roles that users have, integration data, cache handling, and code information.

## Endpoint List

* v2/caches
* v2/clinicians/rolefunctions/{id}
* v2/clinicians/roles
* v2/clinicians/roles/{id}
* v2/clinicians/roles/{id}/staff
* v2/clinicians/roles/{roleId}/all-functions
* v2/clinicians/roles/{roleId}/available-functions
* v2/clinicians/roles/{roleId}/functions
* v2/clinicians/roles/{roleId}/functions/{functionId}
* v2/clinicians/roles/{roleId}/on-off
* v2/clinicians/roles/{roleId}/staffprofiles
* v2/clinicians/roles/functions
* v2/clinicians/roles/infos
* v2/clinicians/roles/names/{roleName}
* v2/clinicians/staff/rolefunctions
* v2/codesets
* v2/CptCodes
* v2/helpcenter/admin/url
* v2/helpcenter/customer/url
* v2/helpcenter/physician/url
* v2/integrations/hospitalpartner/{hospitalId}
* v2/integrations/hospitalpartner/{hospitalId}/partner/{partnerId}
* v2/integrations/hospitalpartner/{hospitalId}/partner/{partnerId}/fields
* v2/integrations/hospitalstaff/synced/{userId}
* v2/integrations/partner
* v2/integrations/partner/{partnerId}
* v2/integrations/partnersettings/{partnerId}
* v2/integrations/patients/synced/{patientId}
* v2/meetings/{meetingId}/participants
* v2/people
* v2/people/{personId}/telecoms
* v2/people/{personId}/telecoms/{telecomId}
* v2/smstemplates
* v2/smstemplates/hospitals/{id}
* v2/smstemplates/{smsTemplateId}
* v2.1/log-messages
* v2.1/patients/registrations/availability
* v2.1/people
* v2.1/users/current-time

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Getting Help Center URLs

The help center URLs for ZenDesk which a user would need depend on their user type.
<br>
Administrators: __v2/helpcenter/admin/url__
<br>
Hospital Clients: __v2/helpcenter/customer/url__
<br>
Physicians: __v2/helpcenter/physician/url__

### Meetings

Use __*GET* v2/meetings/{meetingId}/participants__ to get a list of participants in a meeting.

### Partner Integrations and Configurations

1. Use __*GET*__ or __*POST* v2/integrations/partner__ to access or create partner information.
2. Use __v2/integrations/partner/{partnerId}__ to access, delete, or edit a partner. To edit the partner, use __*PUT*__, not __*POST*__.
3. Use __*GET*__ or __*PUT* v2/integrations/partnersettings/{partnerId}__ to access or edit partner settings.
4. Use __*GET*__ or __*POST* v2/integrations/hospitalpartner/{hospitalId}__ to access or set up partners configured for a specific hospital.
5. Use __v2/integrations/hospitalpartner/{hospitalId}/partner/{partnerId}__ to access, edit, or delete partner settings. To edit the settings, use __*PUT*__, not __*POST*__.
6. Use __*GET* v2/integrations/hospitalpartner/{hospitalId}/partner/{partnerId}/fields__ to get hospital settings that a partner needs to set up.

Part of partner configuration sometimes involves linking profies to a third party EHR (electronic health record) system. The following endpoints get whether profiles are synced to a third party EHR.
<br>
User profile: __v2/integrations/hospitalstaff/synced/{userId}__
<br>
Patient profile: __v2/integrations/patients/synced/{patientId}__

### People

Patients, physicians, and other users are handled in the system as "people," which encapsulates all of their common attributes.

1. Use __*GET* v2.1/people__ to get a person by their email address.
2. Use __*POST* v2/people__ to create a person in the system.
3. Use __*GET*__ or __*POST* v2/people/{personId}/telecoms__ to get existing or add new telecoms connected to a person.
4. Use __*DELETE* v2/people/{personId}/telecoms/{telecomId}__ to delete a telecom connected to a person.

### Roles

To manipulate roles, a user must have the necessary permissions to add or edit roles and their functions. Use __*GET*__ on the following endpoints to ensure that users have the proper permissions for role editing.

1. __v2/clinicians/rolefunctions/{id}__: Whether a user has permission to add or edit roles
2. __v2/clinicians/staff/rolefunctions__: Validate a user's permissions for roles

Use the following endpoints to manipulate roles. These endpoints do not involve assignment to users or modification of users' permissions, but rather general information that the system uses when evaluating roles themselves.

1. Use __*GET*__ or __*POST* v2/clinicians/roles__ to access roles in the system or add new roles.
2. Use __*DELETE* v2/clinicians/roles/{id}__ to delete a role from the system.
3. Use __*GET* v2/clinicians/roles/infos__ to get all information about a role.
4. Use __*GET* v2/clinicians/roles/names/{roleName}__ to make sure a role name is valid.

Use the following endpoints to manipulate functions which are associated with roles:

1. Use __*POST*__ or __*DELETE* v2/clinicians/roles/{roleId}/all-functions__ to add all available role functions to, or remove all available role functions from, a particular role.
2. Use __*GET* v2/clinicians/roles/{roleId}/available-functions__ to access available functions that can be assigned to a role.
3. Use __*GET*__ or __*POST* v2/clinicians/roles/{roleId}/functions__ to get whether a function is assigned to a role, or add a function to a role.
4. Use __*DELETE* v2/clinicians/roles/{roleId}/functions/{functionId}__ to delete a function from a role.
5. Use __*GET* v2/clinicians/roles/functions__ to get all available role functions.

Use the following endpoints to associate roles with staff members:

1. Use __*POST*__ or __*DELETE* v2/clinicians/roles/{id}/staff__ to assign a role to, or delete a role from, a staff member.
2. Use __*GET* v2/clinicians/roles/{roleId}/staffprofiles__ to get all staff profiles which have a particular role.
3. Use __*PUT* v2/clinicians/roles/{roleId}/on-off__ to activate or deactivate a role a staff member has, without removing the role from their profile.

### SMS Templates

Use the following endpoints to handle SMS messaging.

1. Use __*POST* v2/smstemplates__ to create a new SMS template.
2. Use __*GET*__ or __*PUT* v2/smstemplates/hospitals/{id}__ to access or edit a SMS template associated with a hospital
3. Use __*DELETE* v2/smstemplates/{smsTemplateId}__ to delete a SMS template.

### System Support

The following endpoints are used to help support the system in running well.

1. Use __*DELETE* v2/caches__ to delete memory caches.
2. Use __*GET* v2/codesets__ to get code sets.
3. Use __*GET* v2/CptCodes__ to get CPT codes.
4. Use __*POST* v2.1/log-messages__ to store system log messages.
5. Use __*GET* v2.1/patients/registrations/availability__ to get whether a patient can be registered in the system.
6. Use __*GET* v2.1/users/current-time__ to get the current time in the user's time zone.
7. Use __*GET* v2/timezones__ to get a list of time zones used by system participants.