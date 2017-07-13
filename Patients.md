# Purpose

The **Patients** API accesses and modifies data about patients. The current v2 API has this functionality spread over various endpoints corresponding loosely to who may access this data. In a future version of the API, the endpoints will be standardized according to their function under the "patients" resource.

# Endpoint List

* v2/admin/patient/{patientId}/dependent
  ([POST](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_admin_patient_patientId_dependent))
* v2/admin/patient/{patientId}/dependent/{dependentId}/relationship
* v2/admin/patients
  ([GET](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/get_v2_admin_patients))
  ([POST](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/post_v2_admin_patients))
* v2/admin/patients/{id}
  ([DELETE](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/delete_v2_admin_patients_id))
* v2/admin/patients/onboardEmailSetting
* /v2/emails/cousers/invitations
* v2/familygroups/couser
* v2/familygroups/dependents
* v2/patients/{patientId}/familygroup/adults
* v2/patients/{patientId}/familyprofiles/dependents
* v2/patients/couser-tokens/{token}/patient-profile
* v2/patients/familygroup/{patientId}/relationship
* v2/patients/familygroup/adults
* v2/patients/familyprofiles/dependents
* v2/patients/mail/resetPassword
* v2/patients/medicalhistory/{patientId}
* v2/patients/medicalprofile
* v2/patients/medicalprofile/{patientId}
* v2/patients/payments
* v2/patients/profile
* v2/patients/profile/{patientId}
* v2/patients/updateuserprofile
* v2/patients/userprofile
* v2.1/patients/{patientId}/details
* v2.1/patients/authorized-patients
* v2.1/patients/cousers/{patientId}
* v2.1/patients/details
* v2.1/patients/favorite-clinicians
* v2.1/patients/favorite-clinicians/{targetId}

The following endpoints can be considered part of the "Account Management and SSO" category, as well as the "Patients" category.
See the "Account Management and SSO" category for how to use these endpoints.

* v2/patients
* v2/patients/couser-tokens/{token}/email
* v2/patients/cousers
  ([POST](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_patients_cousers))
* v2/patients/profiles/{patientId}
* v2/patients/single-trip-registration
* v2/patients/single-trip-registration/resend-onboarding-email

# Recipes

Any endpoints that handle administrative functions are also listed under the "Administrative Functions" page.

## Checking For a Patient's Presence in the System

Use __[*GET* v2/admin/patients](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/get_v2_admin_patients)__ to determine if a user exists in the system. This endpoint requires physician or administrative permissions to run properly.

## Creating Patients, Dependents, and Co-Users

Use __*POST*__ on the following endpoints to create a patient, dependent, or co-user. The administrative functions require physician or administrative permissions to run properly, but patients can add co-users to their profiles themselves.

* Create Patient: __[*POST* v2/admin/patients](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/post_v2_admin_patients)__
* Create Dependent: __[*POST* v2/admin/patient/{patientId}/dependent](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_admin_patient_patientId_dependent)__
* Create Co-User: __[*POST* v2/patients/cousers](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_patients_cousers)__

## Co-Users

Use the following sequence of endpoint calls to handle co-users.

1. Use __*POST* v2/familygroups/couser__ to invite a new co-user to the system.
2. Use __*POST* /v2/emails/cousers/invitations__ to send or resend a co-user's invitation email to the system.
3. Use __*POST* v2/patients/couser-tokens/{token}/patient-profile__ to save a co-user's profile.
4. Use __*DELETE* v2.1/patients/cousers/{patientId}__ to deactivate a co-user.

Patients can be authorized to see other patients' information (such as dependents), but not be co-users of their accounts. In those cases, use __*GET* v2.1/patients/authorized-patients__ to get the authorized people.

## Deactivating a Patient

Use __[*DELETE* v2/admin/patients/{id}](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/delete_v2_admin_patients_id)__ to deactivate a patient. This does not remove the patient from the SnapMD system, but it sets its status to "Inactive." This endpoint requires administrative privileges.

## Dependents

1. Use __*POST* v2/familygroups/dependents__ to create a dependent.
2. Use __*PUT* v2/patients/familygroup/{patientId}/relationship__ to update the relationship between a dependent and guardian.

## Family Groups

A patient's family group includes family members and dependents, who may also be patients, but may not be.

Use __*GET*__ on any of the following endpoints to get the adults contained in a patient's faimily group. The endpoints are not strict aliases, and return information in slightly different ways.

1. __v2/patients/{patientId}/familygroup/adults__
2. __v2/patients/familygroup/adults__

Use __*GET*__ on any of the following endpoints to get the dependents contained in a patient's faimily group. The endpoints are not strict aliases, and return information in slightly different ways.

1. __v2/patients/{patientId}/familyprofiles/dependents__
2. __v2/patients/familyprofiles/dependents__

## Favorite Physicians

1. Use __*GET*__ or __*POST* v2.1/patients/favorite-clinicians__ to get or update a patient's preferred physicians.
2. Use __*DELETE* v2.1/patients/favorite-clinicians/{targetId}__ to delete a patient's preferred physician(s).

## Medical History

Use __*GET* v2/patients/medicalhistory/{patientId}__ to get a patient's medical history.

## Patient Profiles

The following endpoints can create new patient profiles. They are aliases and can do the exact same things, so it is best to use the most recent version, v2.1, for maintenance purposes.

1. __v2/patients/profile__
2. __v2.1/patients/details__

The following endpoints can also access patient profiles, but return a slightly different version of the profile than the endpoints above. The endpoints below are aliases, except for the fact that the v2 endpoint has the ability to delete profiles when called with __*DELETE*__, and the v2.1 endpoint does not.

1. __v2/patients/profile/{patientId}__
2. __v2.1/patients/{patientId}/details__

Patient user profiles can be manipulated with the following endpoints. Note that user profiles are not the same as medical profiles.

1. Use __*PUT* v2/patients/updateuserprofile__ to edit a user profile.
2. Use __*GET* v2/patients/userprofile__ to get a user profile.

Patient medical profiles are similar to patient profiles, but hold slightly different information. Use the following endpoints to manipulate them.

1. Use __*POST* v2/patients/medicalprofile__ to create a patient's medical profile.
2. Use __*GET*__ or __*PUT* v2/patients/medicalprofile/{patientId}__ to access or edit a patient's medical profile.

Use __*GET*__ or __*POST* v2/patients/payments__ to get or create a patient's payment profile.

## Password Reset

Use __*POST* v2/patients/mail/resetPassword__ to send and email to a patient to reset their password.