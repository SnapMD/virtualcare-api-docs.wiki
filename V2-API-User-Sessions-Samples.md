## User Sessions Samples for _`v2/account/token`_ [DEPRECATED]

#### _The information below is intended ONLY for those clients that are currently using the `*deprecated*` *POST* `v2/account/token` API._


#### The most recent version of the `Token API` can be found [here](https://github.com/SnapMD/virtualcare-api-docs/wiki/V3-API-User-Sessions)

-----

*POST* `v2/account/token`

#### 1. Create access token with SnapMD issued credential, which has proper permissions 
* Call `Token API` to create access token
```
POST v2/account/token
```
&nbsp;&nbsp;&nbsp;headers:
```
X-Api-Key:your_api_key
X-Developer-Id:your_developer_id
```
&nbsp;&nbsp;&nbsp;body:
```
{
  "userTypeId": 2,
  "hospitalId": "your_hospital_id",
  "email": "your_admin@domain.com",
  "password": "your_password"
}
```