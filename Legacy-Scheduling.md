The following documents our legacy pre-scheduling-block appointment API endpoints. They should not be used for new development, but are left in place for current clients until the new API is available for the sandbox.

## Schedule an encounter
In order for a clinician to create an appointment, he or she must have **Schedule Consultations** permissions.

    POST v2/admin/schedule/consultations

    {
      "id": 1,
      "consultationId": 1,
      "assignedDoctorUsername": "sample string 2",
      "patientUsername": "sample string 3",
      "patient": {
        "$id": "2",
        "id": 1,
        "primaryPhysician": "sample string 2",
        "name": "sample string 3",
        "address": "sample string 4",
        "city": "sample string 5",
        "zipCode": "sample string 6",
        "gender": "sample string 7",
        "dob": "2015-11-05T18:06:09.4561213Z"
      },
      "isNoCharge": true,
      "primaryConsern": "sample string 5",
      "secondaryConsern": "sample string 6",
      "note": "sample string 7",
      "scheduledTime": "2015-11-05T18:06:09.4571214Z",
      "doctorName": "sample string 8",
      "profileImagePath": "sample string 9",
      "schedulingReasonType": 1,
      "prevConsultationID": 1,
      "scheduledFrom": "sample string 10"
    }

## List a patient's upcoming consultations

    GET v2/patients/scheduledconsultations
