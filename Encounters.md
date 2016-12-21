# Encounters

## Purpose

The Encounters API handles interactions between patients and medical staff. Medical staff can be doctors, nurses, or a number of other hospital positions. The v2 API refers to encounters in multiple terms, and their functionality can be found under a variety of resources. These endpoints will be standardized under the "encounters" resource in a future version of the API. All endpoints listed here are part of the Encounters API. Some duplications exist among the v2 and v2.1 endpoints, where the same functionality exists under renamed endpoints.

## Endpoint List

* v2/admin/consultations
* v2/clinicians/consultations/{consultation}
* v2/clinicians/dashboard/consultations/{startDate}/{endDate}
* v2/consultations/{consultationId}/snapshots
* v2/consultations/{consultationId}/snapshots/{shapshotFileId}
* v2/participants/appointments
* v2/patients/{patientId}/consultations
* v2/patients/{patientId}/consultations/status/{statusId}
* v2/patients/activeconsultations/{consultationId}
* v2/patients/activeconsultations/{consultationId}/alive-timestamp
* v2/patients/availableconsultations
* v2/patients/consultations
* v2/patients/consultations/{consultationId}/all
* v2/patients/consultations/{consultationId}/connection-status
* v2/patients/consultations/{consultationId}/intake
* v2/patients/consultations/{consultationId}/participants
* v2/patients/consultations/{consultationId}/participants/tokens
* v2/patients/consultations/activeconsultations
* v2/patients/consultations/participants
* v2/patients/consultations/participants/{participantId}
* v2/patients/consultations/participants/{participantId}/invitation
* v2/patients/consultations/participants/{participantId}/tokens
* v2/physicians/appointments/{id}
* v2/physicians/appointments/{id}/all
* v2/physicians/appointments/{id}/videokey
* v2/schedule/concern/primary
* v2/schedule/concern/primary/other
* v2/schedule/concern/secondary
* v2/schedule/concern/secondary/other
* v2/schedule/consultations/{id}
* v2.1/clinicians/consultations/{id}
* v2.1/clinicians/consultations/{id}/markasfullfill
* v2.1/clinicians/consultations/{id}/participant-video-key
* v2.1/clinicians/consultations/{id}/verbose
* v2.1/participants/consultations
* v2.1/patients/{personId}/encounters
* v2.1/patients/consultations/{consultationid}/markasfullfill
* v2.1/patients/consultations/on-demand

## Recipes

Any endpoints that handle administrative functions are listed under the "Administrative Functions" page.

### Active Encounters

1. Use __*PUT* v2/patients/activeconsultations/{consultationId}/alive-timestamp__ to update an active encounter's timestamp.
2. Use __*DELETE* v2/patients/activeconsultations/{consultationId}__ to end an active encounter.

### Creating Encounters

Use __*POST* v2.1/patients/{personId}/encounters__ to create an encounter based on a user's global person ID.

### Completing Encounters

Use one of the following endpoints to mark an encounter as complete:

1. __*POST* v2.1/clinicians/consultations/{id}/markasfullfill__
2. __*POST* v2.1/patients/consultations/{consultationid}/markasfullfill__

### Getting Encounter Data

Use __*GET*__ on one of the following endpoints to retrieve information about an encounter by the encounter's ID. This information includes data about what happened in the encounter, and does not include information about the participants.

1. __v2/physicians/appointments/{id}__
2. __v2.1/clinicians/consultations/{id}__

Use __*GET*__ on one of the following endpoints to retrieve information as described above, but including data about the participants involved in the encounter.

1. __v2/physicians/appointments/{id}/all__
2. __v2.1/clinicians/consultations/{id}/verbose__

The two endpoints above are aliases for the same information. There are also a number of other endpoints which get encounter information, as follows:

1. __*GET* v2/patients/availableconsultations__: Get current user's available encounters
2. __*GET* v2/patients/consultations/activeconsultations__: Get current user's active encounters
3. __*GET* v2/schedule/consultations/{id}__: Get scheduled encounters
4. __*GET* v2/clinicians/consultations/{consultation}__: Get encounter by ID and status
5. __*GET* v2/patients/{patientId}/consultations__: Get encounters by patient ID
6. __*GET* v2/patients/{patientId}/consultations/status/{statusId}__: Get encounters by patient ID and specific status

Each of these endpoints returns information in a different format; please refer to specific endpoint documentation for more details.

### Handling Encounter Concerns

The "concern" andpoints do not return the concerns of specific encounters, but return lists of possible concerns which clinicians and schedulers may use to flag encounters. These endpoints are:

1. __v2/schedule/concern/primary__
2. __v2/schedule/concern/primary/other__
3. __v2/schedule/concern/secondary__
4. __v2/schedule/concern/secondary/other__

To update primary and secondary concerns, use __*PUT* v2/patients/consultations/{consultationId}/intake__.

The concerns of individual patients are listed in the data returned by other endpoints in this section.

### On-Demand Encounters

Use __*POST*__ on the following two endpoints to create an on-demand encounter:

1. __v2/patients/consultations__
2. __v2.1/patients/consultations/on-demand__

### Patient Information

Use __*GET*__ on one of the following endpoints to retrieve information about patients who were involved in the encounters.

1. __v2/patients/consultations/{consultationId}/all__: Get all available information about encounter patients
2. __v2/clinicians/dashboard/consultations/{startDate}/{endDate}__: Get patient information from encounters between the specified dates

### Participants in Encounters

1. Use __*POST*__ on one of the following endpoints to create tokens for participants:
   * __v2/patients/consultations/{consultationId}/participants/tokens__: Create token using encounter ID 
   * __v2/patients/consultations/participants/{participantId}/tokens__: Create token using participant ID
2. Use __*POST*__ on one of the following endpoints to modify participants:
   * __v2/patients/consultations/{consultationId}/participants__: Add a participant to an encounter
   * __v2/patients/consultations/participants/{participantId}__: Update a participant in an encounter
3. Use __*GET* v2/patients/consultations/participants__ to get information about an encounter's participants.
4. Use __*DELETE* v2/patients/consultations/participants/{participantId}/invitation__ to decline an invitation to be a particpant in an encounter.

### Recent Encounters

Use __*GET*__ on one of the following endpoints to retrieve information about the last encounter the current user was involved in.

1. __v2/participants/appointments__
2. __v2.1/participants/consultations__

### Remote Conferences

Use __*GET*__ on one of the following  endpoints to retrieve video keys for remote conferences.

1. __v2/physicians/appointments/{id}/videokey__
2. __v2.1/clinicians/consultations/{id}/participant-video-key__

Use __*GET* v2/patients/consultations/{consultationId}/connection-status__ to check the connection status of these remote conferences.

### Snapshots

1. Use __*GET*__ or __*POST* v2/consultations/{consultationId}/snapshots__ to get or update an encounter snapshot by encounter ID.
2. Use __*GET*__ or __*DELETE* v2/consultations/{consultationId}/snapshots/{shapshotFileId}__ to get or delete an encounter snapshot by encounter ID and snapshot file ID.