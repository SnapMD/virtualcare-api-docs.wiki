# Purpose

Administrative functions are usually part of various other APIs as places where certain data are only available to those with the proper privileges, but there are some functions which are unique to this section. All administrative functions are consolidated in this section, but they are also present in the APIs they are normally encapuslated in. When the APIs are standardized in the future, these endpoints will likely be structured differently, but it will remain obvious that they require administrative privileges.

All endpoints which are listed as hyperlinks can be followed to our [official documentation](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/). Links connected to endpoints navigate directly to that particular endpoint's documentation, which contains data models, usage examples, and response structures.

# Endpoint List

* v2/admin/clients
* v2/admin/clients/{hospitalId}
* v2/admin/clients/{hospitalId}/contacts
* v2/admin/clients/{hospitalId}/contacts/{contactId}
* v2/admin/clients/{hospitalId}/seats
* v2/admin/clients/{hospitalId}/sites
* v2/admin/clients/{hospitalId}/sites/{siteId}
* v2/admin/clients/types
* v2/admin/consultations
* v2/admin/hospitals/{hospitalId}/locations
* v2/admin/hospitals/{hospitalId}/organizations
* v2/admin/hospitals/settings/{hospitalId}
* v2/admin/integration-logs
* v2/admin/log-messages
* v2/admin/patient/{patientId}/dependent
  ([POST](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_admin_patient_patientId_dependent))
* v2/admin/patient/{patientId}/dependent/{dependentId}/relationship
* v2/admin/patients
  ([GET](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/get_v2_admin_patients))
  ([POST](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/post_v2_admin_patients))
* v2/admin/patients/{id}
  ([DELETE](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/delete_v2_admin_patients_id))
* v2/admin/patients/onboardEmailSetting
* v2/admin/patients/send-onboarding-email
* v2/admin/pendingaccounts
* v2/admin/pendingaccounts/{id}
* v2/admin/snapservices/logs/{id}
* v2/admin/userstaffprofile
* v2/clinicians/staffs/{adminUserId}/tags
* v2/filesharing/folder/admin
* v2.1/admin/postalcodes
* v2.1/admin/postalcodes/{id}
* v2.1/admin/rules
* v2.1/admin/rules/{id}
* v2.1/admin/rules/{id}/patient-organization-rules
* v2.1/admin/rules/{id}/subject-address-rules
* v2.1/admin/rules/{id}/subject-distance-rules
* v2.1/admin/rules/patient-organization-rules
* v2.1/admin/rules/rule-categories
* v2.1/admin/rules/rule-sets
* v2.1/admin/rules/rule-sets/{id}
* v2.1/admin/rules/rule-templates
* v2.1/admin/rules/rule-templates/{id}
* v2.1/admin/rules/subject-address-meta-rules
* v2.1/admin/rules/subject-address-rules
* v2.1/admin/rules/subject-distance-rules
* v2.1/clinicians/profile

# Recipes

## Accounts 

1. Use __*POST* v2/admin/patients/send-onboarding-email__ to send an onboarding email.
2. Use __*PUT* v2/admin/pendingaccounts__ to update a pending account profile.
3. Use __*GET* v2/admin/pendingaccounts/{id}__ to get a pending account profile.

## Checking For a Patient's Presence in the System

Use __[*GET* v2/admin/patients](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/get_v2_admin_patients)__ to determine if a user exists in the system. This endpoint requires physician or administrative permissions to run properly.

## Clients

1. Use __*GET*__ or __*POST* v2/admin/clients__ to get details of clients in the system, or to create new clients.
2. Use __v2/admin/clients/{hospitalId}__ to get, update, or deactivate client details by hospital ID. Use _*GET*__, __*PUT*__, or __*DELETE*__, not __*POST*__.
3. Use __*PUT* v2/admin/clients/{hospitalId}/contacts/{contactId}__ to edit a hospital contact entry.
4. Use __*GET* v2/admin/clients/{hospitalId}/seats__ to get the available client seats for a hospital.
5. Use __*GET*__ or __*POST* v2/admin/clients/{hospitalId}/sites__ to get a list of hospital sites or create a new hospital site.
6. Use __*GET*__ or __*PUT* v2/admin/clients/{hospitalId}/sites/{siteId}__ to access or edit a hospital site.
7. Use __*GET* v2/admin/clients/types__ to get a list of client types.

## Creating Patients and Dependents

Use __*POST*__ on the following endpoints to create a patient or dependent.

* Create Patient: __[*POST* v2/admin/patients](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/post_v2_admin_patients)__
* Create Dependent: __[*POST* v2/admin/patient/{patientId}/dependent](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Patients/post_v2_admin_patient_patientId_dependent)__

## Deactivating a Patient

Use __[*DELETE* v2/admin/patients/{id}](https://snapmd.github.io/virtualcare-api-docs/swagger-ui/#!/Administrative_Functions/delete_v2_admin_patients_id)__ to deactivate a patient. This does not remove the patient from the SnapMD system, but it sets its status to "Inactive." This endpoint requires administrative privileges.

## Dependents

1. Use __*POST* v2/admin/patient/{patientId}/dependent__ to create a new dependent linked to a patient.
2. Use __*PUT* v2/admin/patient/{patientId}/dependent/{dependentId}/relationship__ to edit a relatinship with a dependent.

## Encounters

1. Use __*GET* v2/admin/consultations__ to get all encounters for a hospital.

## Hospitals

1. Use __*GET* v2/admin/hospitals/{hospitalId}/locations__ to get all hospital locations.
2. Use __*GET* v2/admin/hospitals/{hospitalId}/organizations__ to get all organizations related to a hospital.
3. Use __*GET*__ or __*PUT* v2/admin/hospitals/settings/{hospitalId}__ to get or edit hospital settings.
4. Use __*GET* v2/admin/patients/onboardEmailSetting__ to get whether the current user's hospital has the ability to send onboard emails.
5. Use __*GET* v2/filesharing/folder/admin__ to get the shared folder a hospital uses.

## Log Messages

1. Use __*GET* v2/admin/integration-logs__ to get integration log messages.
2. Use __*GET* v2/admin/log-messages__ to get log messages.
3. Use __*GET* v2/admin/snapservices/logs/{id}__ to get the last 100 log records for a service.

## Patients

Use __*POST* v2/admin/patients__ to import a patient with minimum data.

## Postal Codes

1. Use __*GET*__ or __*PUT* v2.1/admin/postalcodes__ to get or add postal codes.
2. Use __*PUT*__ or __*DELETE* v2.1/admin/postalcodes/{id}__ to update or delete a postal code.

## Rules

Use the following endpoints to handle rules.

1. Use __*GET*__ or __*POST* v2.1/admin/rules__ to get all rules, or to add a new rule.
2. Use __*PUT*__ or __*DELETE* v2.1/admin/rules/{id}__ to edit or delete a rule.

Use the following endpoints to handle specific rule types. The subject address rules are the only rules currently implemented on all systems.

1. Use __*PUT* v2.1/admin/rules/{id}/patient-organization-rules__ to edit a patient organization rule.
2. Use __*PUT* v2.1/admin/rules/{id}/subject-address-rules__ to edit a subject address rule.
3. Use __*GET* v2.1/admin/rules/subject-address-meta-rules__ to access rules which contain info to make subject address rules.
4. Use __*PUT* v2.1/admin/rules/{id}/subject-distance-rules__ to edit a subject distance rule.
5. Use __*POST* v2.1/admin/rules/patient-organization-rules__ to add a patient organization rule.
6. Use __*POST* v2.1/admin/rules/subject-address-rules__ to add a subject address rule.
7. Use __*POST* v2.1/admin/rules/subject-distance-rules__ to add a subject distance rule.

Use the following endpoints to handle rule categories and rule sets.

1. Use __*GET* v2.1/admin/rules/rule-categories__ to access rule categories.
2. Use __*GET*__ or __*POST* v2.1/admin/rules/rule-sets__ to access or add rule sets
3. Use __*PUT*__ or __*DELETE* v2.1/admin/rules/rule-sets/{id}__ to update or delete rule sets by ID.

Use the following endpoints to handle rule templates.

1. Use __*GET*__ or __*POST* v2.1/admin/rules/rule-templates__ to get rule templates or to add a new rule template.
2. Use __*PUT*__ or __*DELETE* v2.1/admin/rules/rule-templates/{id}__ to update or delete a rule template by its ID.

## Tags

1. Use __*POST* v2/clinicians/staffs/{adminUserId}/tags__ to apply a tag to an admin user.

## Users

1. __v2/admin/userstaffprofile__ is an alias for __v2.1/clinicians/profile__.