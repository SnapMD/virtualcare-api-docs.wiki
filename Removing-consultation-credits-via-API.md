Admin rights are required ( _View_Admin_Dashboard_ role function) for all API below.

#### Get a list of patient credits (existed)

```
GET v3/admin/patients/{patientId:int}/payments/credits?includeHistorical={true/false}&includeNew={true/false}
```

includeHistorical=true - old-style credits would be returned (automatically generated from missed appointments)
includeNew=true - new-style credits would be returned (credits explicitly created by provider/admin)

#### Get a list of all hospital credits (new)

```
GET v3/admin/patients/payments/credits?includeHistorical={true/false}&includeNew={true/false}&take={int}&skip={int}
```

includeHistorical=true - old-style credits would be returned (automatically generated from missed appointments)
includeNew=true - new-style credits would be returned (credits explicitly created by provider/admin)
take, skip - paging

#### Remove single credit (new)

```
DELETE v3/admin/patients/payments/{paymentId:guid}/credits
```

Payment is marked as used in consultation/appointment it belongs to.
paymentId is from GET API response.
