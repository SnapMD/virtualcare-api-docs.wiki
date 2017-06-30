# Account Management and SSO

## Purpose

The Account Management and SSO API handles account details and SSO information. Most of these endpoints need some sort of administrative privilege in order to run them, but others can be used without those privileges to double-check initial account setup. In a future version of the API, these will be standardized under the "accounts" resource. The exception to this will be the "hello" resource, which will remain as is (but newly versioned).

## Endpoint List

* v2/account/couser/tokens/{token}/{codesetId}
* v2/account/password
* v2/account/token
* v2/account/user
* v2/account/user/tokens/{token}/{codesetId}
* v2/admin/patients/send-onboarding-email
* v2/admin/pendingaccounts
* v2/admin/pendingaccounts/{id}
* v2/clinicians/staffaccounts
* v2/clinicians/staffs/activation
* v2/mail/participants/{participantId}
* /v2/mail/resetPassword
* v2.1/hello/api-keys
* v2/patient/onboard/createPassword
* v2/patients/account-activation
* v2/patients/accountsettings

The following endpoints can be considered part of the "Account Management and SSO" category, as well as the "Patients" category.

* v2/patients
* v2/patients/couser-tokens/{token}/email
* v2/patients/cousers
* v2/patients/profiles/{patientId}
* v2/patients/single-trip-registration
* v2/patients/single-trip-registration/resend-onboarding-email

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Access Tokens

Use __*GET* v2/account/token__ to get an access token for the system, and __*GET* v2.1/hello/api-keys__ to get API keys for a second level of authentication.

Both users and co-users require validated tokens to access the system. The validation process for each token type is slightly different, but the endpoints for each are structured similarly. Use __*GET*__ on these endpoints to validate tokens.

1. __v2/account/couser/tokens/{token}/{codesetId}__
2. __v2/account/user/tokens/{token}/{codesetId}__

### Account Modification

Use __*GET*__ or __*DELETE* v2/clinicians/staffaccounts__ to access or delete physician accounts. The information returned or deleted also includes logins.

The activation process differs between patient and staff accounts. Use the following endpoints for account activation:
<br>
Staff: __*POST* v2/clinicians/staffs/activation__
<br>
Patients: __*PUT* v2/patients/account-activation__

A patient account's password can be changed using __*PUT* v2/patient/onboard/createPassword__, while other patient account settings can be accessed or changed using __*GET*__ or __*PUT* v2/patients/accountsettings__. Send an email to reset an account password with __*POST* /v2/mail/resetPassword__.

### Invitations

Use __*POST* v2/mail/participants/{participantId}__ to send an email invitation to a participant.

### Patient Account Handling

To handle new patient registration, use __*POST*__ on these endpoints:

1. __v2/patients/single-trip-registration__: Register a patient.
2. __v2/patients/single-trip-registration/resend-onboarding-email__: Resend a registration email to a patient.

The following endpoints are part of both the account management API and the patient API.

1. Use __*POST* v2/patients__ to create a new patient account.
2. Use __*GET*__ or __*DELETE* v2/patients/profiles/{patientId}__ to access or delete a patient profile.

### Co-Users

Co-users have the ability to use a patient's account in adition to that patient.

Use __*POST* v2/patients/cousers__ to create a new co-user account a profile, and __*GET* v2/patients/couser-tokens/{token}/email__ to get the email address associated with the co-user.

### Testing The API

1. Use GET v2.1/hello/api-keys to get API keys to confirm that configuration of the API is correct for a particular client.
2. Use POST v2/account/password to set (or reset, as necessary) the user's password.
3. Use GET v2/account/user to get the current user's login information.

If this sequence of calls works properly, the full API is ready for use.