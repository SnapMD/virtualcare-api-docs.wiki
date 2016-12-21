# Clinical Services

## Purpose

The Clinical Services API handles special services offered by certain hospitals.

## Endpoint List

* v2/clinicians/eprescription
* v2/integrations/eprescription/ssocontext

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Using E-Prescriptions

E-Prescriptions are enabled for some clients, and the SnapMD system records login credentials for these external systems.

1. Use __*GET* v2/clinicians/eprescription__ to get a physician's login data for E-Prescriptions.
2. Use __*POST* v2/integrations/eprescription/ssocontext__ to add or change a physician's login data for E-Prescriptions.
