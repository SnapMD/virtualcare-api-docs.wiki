# Group API

Patients and clinicians may be assigned to groups. Groups are used for filtering and other purposes.

Groups are combined into the tree, more precisely, two distinct trees: patients groups and providers groups. Those two trees do not intersect, i.e. provider can not be assigned to patients group and vice versa.

 ![Group Dialog](group-dialog.png)

Each hospital has its own groups which also do not intersect.

In theory, user may be assigned to any groups/subgroups, but in fact API respects the hierarchical structure and users assigned to a subgroup will also be assigned to all its parent groups. Although the user may be assigned to some parent group and none of its subgroups.

Patient and provider groups APIs are almost symmetric, although provider groups API is older and contains some outdated methods.

Read-only API methods are accessible by any registered user, methods which create/modify/delete groups are accessible by hospital admins. **No other permissions (role functions) are checked!**

# Patients groups API

Patients groups API methods are located in _SnapMD.Web.Api.Patients.Controllers.PatientsGroupsController_ class.

## Get complete group tree

| _URL_ | GET https://{{host}}/api/v2/patients/groups |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [List&lt;PatientsGroupResponse&gt;](Patient-Group-API-Request-Response-Structures#list-of-patientsgroupresponse) |

Returns complete patients groups tree along with patients assigned to each group. Result is a list of all top-level groups with members (patients) and subgroups.

## Get groups assigned to particular patient

| _URL_ | GET https://{{host}}/api/v2/patients/groups |
| --- | --- |
| _Query parameters_ | patientId=&lt;int&gt; |
| _Body_ | no |
| _Result_ | [List&lt;PatientsGroupResponse&gt;](Patient-Group-API-Request-Response-Structures#list-of-patientsgroupresponse) |

Returns a list of groups (at any hierarchy level) assigned to a patient with given _patientId_. No members or subgroups for groups are returned, only the groups themselves.

## Get particular patients group

| _URL_ | GET https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [PatientsGroupResponse](Patient-Group-API-Request-Response-Structures#patientsgroupresponse) |

Returns a group with specified _groupId_ along with members and subgroups.

## Create or update patients group

| _URL_ | POST https://{{host}}/api/v2/patients/groups <br /> PUT https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | [PatientsGroupRequest](Patient-Group-API-Request-Response-Structures#patientsgrouprequest) |
| _Result_ | [PatientsGroupResponse](Patient-Group-API-Request-Response-Structures#patientsgroupresponse) |

Creates (if groupId==null, for POST only) or updates (if groupId!=null) patients group. May change any parameter of the group, including parent group id, thus changing groups hierarchy. Can not create subgroups.

This method is also able to assign patients to a group (_PatientsIds_ property of the request body), but **It&#39;s not recommended** , because it can&#39;t unassign patients and is inconsistent with hierarchical groups structure. Use &quot;_v2/patients/groups/patients_&quot; methods below instead.

Returns updated group definition with complete subtree (_subgroups_ property) and assigned patients (_members_ property).

## Remove patients group

| _URL_ | DELETE https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | HTTP response code and string message |

Removes the group with all it subgroups. If a group or any subgroup contains patients, request fails.

## Assign patients to groups

| _URL_ | POST https://{{host}}/api/v2/patients/groups/patients <br/> PUT https://{{host}}/api/v2/patients/groups/patients |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] PatientsIds |
| _Result_ | HTTP response code |

Assigns all specified patients to all specified groups and their parents up to the top level groups.

PUT method just adds specified patients to groups, POST completely replaces assigned patients in the groups.

## Removes patients from groups

| _URL_ | DELETE https://{{host}}/api/v2/patients/groups/patients |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] PatientsIds |
| _Result_ | HTTP response code |

Removes all specified patients from all specified groups and their subgroups down to the terminal level groups.

PUT method just adds specified patients to groups, POST completely replaces assigned patients in the groups.

# Providers groups API

Providers groups API methods are located in _SnapMD.Web.Api.Patients.Clinicians.GroupsController_ class.

**Warning.** _ClinicianId_ in this API is actually _User.UserId_, not _HospitalStaffProfile.StaffId_.

## Get complete group tree

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [List&lt;ClinicianGroupResponse&gt;](Provider-Group-API-Request-Response-Structures#list-of-cliniciangroupresponse) |

Returns complete providers groups tree along with providers assigned to each group. Result is a list of all top-level groups with members (providers) and subgroups.

## Get groups assigned to particular provider

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups |
| --- | --- |
| _Query parameters_ | clinicianId=&lt;int&gt; |
| _Body_ | no |
| _Result_ | [List&lt;ClinicianGroupResponse&gt;](Provider-Group-API-Request-Response-Structures#list-of-cliniciangroupresponse) |

Returns a list of groups (at any hierarchy level) assigned to a clinician with given _clinicianId_ (which is _userId_ in fact). No members or subgroups for groups are returned, only the groups themselves.

## Get particular providers group

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [ClinicianGroupResponse](Provider-Group-API-Request-Response-Structures#cliniciangroupresponse) |

Returns a group with specified _groupId_ along with members and subgroups.

## Create or update providers group

| _URL_ | POST https://{{host}}/api/v2/clinicians/groups <br /> PUT https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | [ClinicianGroupRequest](Provider-Group-API-Request-Response-Structures#cliniciangrouprequest) |
| _Result_ | [ClinicianGroupResponse](Provider-Group-API-Request-Response-Structures#cliniciangroupresponse) |

Creates (if groupId==null, for POST only) or updates (if groupId!=null) providers group. May change any parameter of the group, including parent group id, thus changing groups hierarchy. Can not create subgroups.

This method is also able to assign providers to a group (_ClinicianIds_ property of the request body), but **It&#39;s not recommended** , because it can&#39;t unassign providers and is inconsistent with hierarchical groups structure. Use &quot;_v2/clinicians/groups/clinicians_&quot; methods below instead.

Returns updated group definition with complete subtree (_subgroups_ property) and assigned providers (_members_ property).

## Remove providers group

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | HTTP response code and string message |

Removes the group with all it subgroups. If a group or any subgroup contains providers, request fails.

## Assign providers to groups

| _URL_ | POST https://{{host}}/api/v2/clinicians/groups/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] ClinicianIds |
| _Result_ | HTTP response code |

Assigns all specified providers to all specified groups and their parents up to the top level groups. Group assignment is completely replaced, so providers not in a list are removed from a group.

PUT method just adds specified patients to groups, POST completely replaces assigned patients in the groups.

## Assign providers to a group

| _URL_ | PUT https://{{host}}/api/v2/ clinicians/groups/{groupId}/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Assigns all specified providers to a specified group and its parents up to the top level groups.

## Removes providers from a group

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId}/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Removes all specified providers from a specified group and its subgroups down to the terminal level groups.

## Removes providers from a group (obsolete)

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId}/clinicians/{clinicianId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Removes  specified provider from a specified group.

This method is not recommended, because it does not remove provider from subgroups. Use &quot;_v2/clinicians/groups/{groupId}/clinicians_&quot; above instead.