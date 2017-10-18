# Hospitals and Staff

## Purpose

The Hospitals and Staff API handles information about hospitals and the staff that work there, including doctors, nurses, and other clinicians. In the future, these endpoints will be standardized under the "hospitals" resource.

## Endpoint List

* v2/admin/clients
* v2/admin/clients/{hospitalId}
* v2/admin/clients/{hospitalId}/contacts
* v2/admin/clients/{hospitalId}/contacts/{contactId}
* v2/admin/clients/{hospitalId}/seats
* v2/admin/clients/{hospitalId}/sites
* v2/admin/clients/{hospitalId}/sites/{siteId}
* v2/admin/clients/types
* v2/admin/hospitals/{hospitalId}/locations
* v2/admin/hospitals/{hospitalId}/organizations
* v2/admin/hospitals/settings/{hospitalId}
* v2/admin/userstaffprofile
* v2/clinicianprofiles/{id}
* v2/clinicians/{userId}/hospitals/{hospitalId}/roles
* v2/clinicians/{userId}/limit
* v2/clinicians/{userId}/tags
* v2/clinicians/groups
* v2/clinicians/groups/{groupId}
* v2/clinicians/groups/{groupId}/clinicians/{clinicianId}
* v2/clinicians/hospitals/{hospitalId}/tags
* v2/clinicians/patientinteraction
* v2/clinicians/patients
* v2/clinicians/pendingstaffprofile
* v2/clinicians/pendingstaffprofile/{pendingUserId}
* v2/clinicians/staffprofile
* v2/clinicians/staffprofiles/{profileId}
* v2/clinicians/staffprofiles/{userId}
* v2/clinicians/staffprofiles/{userId}/reactivate
* v2/clinicians/staffs/{adminUserId}/tags
* v2/clinicians/tags
* v2/clinicians/tags/{id}
* v2/clinicians/tags/{id}/staff
* v2/clinicians/tagfiles/{id}/staff
* v2/departments/hospital/{hospitalId}
* v2/doctorspeciality/hospital/{hospitalId}
* v2/hospital
* v2/hospital/{hospitalId}
* v2/hospitalAddress
* v2/hospitaladdress/{id}
* v2/hospitals
* v2/hospitals/providers/{partialName}
* v2/hospitals/stafflist
* v2/hospitals/within-users-limit
* v2/integrations/externalappointments/{hospitalId}
* v2/locations
* v2/locations/{id}
* v2/physicians
* v2/physicians/{id}
* v2/physicians/consultation/medicalcodes
* v2/physicians/consultations/activeconsultations
* v2/physicians/consultations/activeconsultations/{consultationId}
* v2/physicians/medicalcodes
* v2/physicians/medicalcodingsconfiguration/{consultationId}
* v2/physicians/soapnotes
* v2/snapmd/hospital/diagnosticcodingsystem/{hospitalId}
* v2.1/clinicians/profile
* v2.1/clinicians/profile-images
* v2.1/patients/profile-images
* v2.1/physicians/{physicianId}/online-status
* v2.1/providers
* v2.1/providers/{hospitalId}
* v2.1/providers/{hospitalId}/clinicians
* v2.1/providers/{hospitalId}/patients
* v2.1/providers/{hospitalId}/patients/{patientId}
* v2.1/providers/{hospitalId}/users/{clinicianUserId}/clinician/person
* v2.1/providers/list/{partialName}
* v2.1/providers/profile-images

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Encounters

1. Use __*GET* v2/physicians/consultations/activeconsultations__ to get the current physician's active encounters.
2. Use __*DELETE* v2/physicians/consultations/activeconsultations/{consultationId}__ to end an active encounter by ID.

### Getting Physician Information

1. Use __*GET* v2/physicians__ to get a list of physicians.
2. Use __*GET* v2/physicians/{id}__ to get a specific physician's information.
3. Use __*GET* v2/clinicianprofiles/{id}__ to get a physician's profile by ID.
4. Use __*GET* v2/doctorspeciality/hospital/{hospitalId}__ to get a physician's speciality in a hospital.
5. Use __*PUT* v2.1/physicians/{physicianId}/online-status__ to update a physician's status while online.
6. Use __*GET* v2.1/providers/{hospitalId}/users/{clinicianUserId}/clinician/person__ to get a list of people associated with a physician.

### Groups

1. Use __*GET*__ or __*POST* v2/clinicians/groups__ to access or edit the groups a physician belongs to.
2. Use __v2/clinicians/groups/{groupId}__ to access, update, or delete a group by its ID. For updates, __*PUT*__ should be used, not __*POST*__.
3. Use __*DELETE* v2/clinicians/groups/{groupId}/clinicians/{clinicianId}__ to delete a physician from a group.

### Hospitals

Use __*GET*__ on one of the following endpoints to get a hospital's information by its ID. Each version of this endpoint returns information formatted a little differently.

* __v2/hospital/{hospitalId}__
* __v2.1/providers/{hospitalId}__

Use __*GET*__ on one of the following endpoints to get a list of hospitals for the current user.

* __v2/hospitals__
* __v2.1/providers__
* __v2/hospital__ (best not to use this one, but it is still functional)

Use __*GET*__ on one of the following endpoints to get a list of hospitals by searching their proper names.

* __v2/hospitals/providers/{partialName}__
* __v2.1/providers/list/{partialName}__

Use __*GET*__ on one of the following endpoints to get information about hospital addresses.

1. Use __*GET* v2/hospitalAddress__ to get the current user's hospital address.
2. Use __*GET* v2/hospitaladdress{id}__ to get a hospital address by ID.

Use __*GET*__ on one of the following endpoints to get information about people in a hospital.

1. __v2.1/providers/{hospitalId}/clinicians__: Get physicians in a hospital.
2. __v2.1/providers/{hospitalId}/patients__: Get patients in a hospital.
3. __v2.1/providers/{hospitalId}/patients/{patientId}__: Get information about a particular patient in a hospital by their ID.

Use the following endpoints to manipulate a hospital's operating hours.

1. Use __/v2/hospital/{hospitalId}/operatinghours__ to access (__*GET*__), edit (__*PUT*__), or create (__*POST*__) operating hours.
2. Use __*DELETE* /v2/hospital/operatinghours/{id}__ to delete a hospital's operating hours.

Use __*GET* v2/departments/hospital/{hospitalId}__ to get department information by hospital ID.


Use __*GET* v2/hospitals/within-users-limit__ to validate whether the number of users for a hospital is within the required limit.


Use __*GET* v2/integrations/externalappointments/{hospitalId}__ to get external appointments related to a hospital.

### Locations

Use the following endpoints to edit hospital locations.

1. Use __*GET*__ or __*POST* v2/locations__ to access hospital locations or to create a new hospital location.
2. Use __*PUT* v2/locations/{id}__ to edit a hospital location.

### Medical Codes

Use the following endpoints to handle medical codes and coding systems.

1. Use __*POST* v2/physicians/consultation/medicalcodes__ to add or update medical codes.
2. Use __*GET* v2/physicians/medicalcodes__ to access medical codes.
3. Use __*GET* v2/physicians/medicalcodingsconfiguration/{consultationId}__ to get medical code details by encounter ID.
4. Use __*GET*__ or __*PUT* v2/snapmd/hospital/diagnosticcodingsystem/{hospitalId}__ to get information about the secondary (diagnostic) coding system for a hospital.

Use __*POST* v2/physicians/soapnotes__ to create a new Soap Note. Soap Notes contain medical codes and information about encounters and patients.

### Patients

Use the following endpoints to get patient information related to a hospital.

1. Use __*GET* v2/clinicians/patientinteraction__ to check if a physician interacts with patients directly.
2. Use __*GET*__ or __*PUT* v2/clinicians/patients__ to access or edit patient profiles in a hospital.

### Profile Images

Use __*GET*__ on the following endpoints to access profile images, and __*POST*__ to upload profile images. Each endpoint handles a different type of profile image.

Physicians: __v2.1/clinicians/profile-images__
<br>
Patients: __v2.1/patients/profile-images__
<br>
Hospitals: __v2.1/providers/profile-images__

### Roles

1. Use __*GET* v2/clinicians/{userId}/hospitals/{hospitalId}/roles__ to get the user's active roles
2. Use __*GET* v2/clinicians/{userId}/limit__ GET check a user's roles and whether the roles are available in a hospital.
3. Use __*GET* v2/clinicians/roles/infos__ to get the info of the roles, including roleId.

### Tags

Users associated with particular hospitals are marked with tags for organizational purposes.

1. Use __*POST* v2/clinicians/tags__ to create a new user with specific tags.
2. Use __*GET* v2/clinicians/tags__ to access the tags associated with the current user.
3. Use __*DELETE* v2/clinicians/tags/{id}__ to delete a tag associated with a hospital user.
4. Use __*POST*__ or __*DELETE* v2/clinicians/tags/{id}/staff__ to assign or remove a tag from a staff user.
5. Use __*GET* v2/clinicians/{userId}/tags__ to access tags associated with a specific user.
6. Use __*GET* v2/clinicians/hospitals/{hospitalId}/tags__ to access tags associated with a hospital.
7. Use __*POST*__ or __*DELETE* v2/clinicians/tagfiles/{id}/staff__ to assign tag files to or delete tag files from a physician.

### Users

1. Use __*POST* v2/clinicians/pendingstaffprofile__ to create a pending staff user.
2. Use __*PUT* v2/clinicians/pendingstaffprofile/{pendingUserId}__ to edit a pending staff user.
3. Use __*POST* v2/clinicians/staffprofile__ to create a new user in the system who uses SSO.
4. Use __*DELETE* v2/clinicians/staffprofiles/{profileId}__ to remove a staff profile.
5. Use __*PUT* v2/clinicians/staffprofiles/{userId}__ to edit a staff profile.
6. Use __*PUT* v2/clinicians/staffprofiles/{userId}/reactivate__ to reactivate a staff profile.
7. Use __*GET* v2/hospitals/stafflist__ to access a hospital staff list.