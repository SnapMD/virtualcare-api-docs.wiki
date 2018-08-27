# Group API

Patients and clinicians may be assigned to groups. Groups are used for filtering and other purposes.

Groups are combined into the Group Tree (a hierarchy of groups). More precisely, groups are combined into two distinct Group Trees: Patient Groups and Provider Groups. Those two group trees do not intersect; i.e.: The provider cannot be assigned to a Patient Group and vice versa.

 ![Group Dialog](group-dialog.png)

Each hospital has its own groups which also do not intersect.

In theory, a user may be assigned to any group(s)/subgroup(s), but our API respects the hierarchical structure, and users assigned to a subgroup will **also** be assigned to all of its parent groups. However, a user may be assigned to some parent groups but none of its subgroups.

Patient and Provider Group APIs are almost symmetric, although the Provider Group API is older and contains some outdated methods.

As read-only API methods are accessible by any registered user, methods which create/modify/delete groups are accessible by hospital admins. **No other permissions (role functions) are checked!**

# Patient Groups API
## Get Group Tree (new)

| _URL_ | GET https://{{host}}/api/v2/patients/groups/tree |
| --- | --- |
| _Result_ | [List&lt;PatientsGroupResponse&gt;](Patient-Group-API-Request-Response-Structures#list-of-patientsgroupresponse) |

Returns either specified group with subgroups or a list of top-level groups with subgroups..

### _Query parameters_
<table class="help-page-table">
    <thead>
        <tr><th>Name</th><th>Description</th><th>Type</th><th>Additional information</th></tr>
    </thead>
    <tbody>
            <tr>
                <td class="parameter-name">groupId</td>
                <td class="parameter-documentation">
                    <p>Id of the group to return subtree or null to return top-level groups.</p>
                </td>
                <td class="parameter-type">
                    integer
                </td>
                <td class="parameter-annotations">
                        <p>None.</p>
                </td>
            </tr>
            <tr>
                <td class="parameter-name">maxDepth</td>
                <td class="parameter-documentation">
                    <p>Include maximum maxDepth levels of hiererchy. Non-positive values are considered as 1.</p>
                </td>
                <td class="parameter-type">
                    integer
                </td>
                <td class="parameter-annotations">
                            <p>Default value is 2147483647</p>
                </td>
            </tr>
            <tr>
                <td class="parameter-name">subgroups</td>
                <td class="parameter-documentation">
                    <p>Blank-separated list of subgroups ids which should be included to the response regardless of maxDepth.</p>
                </td>
                <td class="parameter-type">
                    string
                </td>
                <td class="parameter-annotations">
                        <p>None.</p>
                </td>
            </tr>
            <tr>
                <td class="parameter-name">includeMembers</td>
                <td class="parameter-documentation">
                    <p>Include patientIds of group members.</p>
                </td>
                <td class="parameter-type">
                    boolean
                </td>
                <td class="parameter-annotations">
                            <p>Default value is False</p>
                </td>
            </tr>
    </tbody>
</table>

---

## Get Complete Group Tree
**Use [v2/patients/groups/tree](#get-group-tree-new) instead if the complete tree is not need.**

| _URL_ | GET https://{{host}}/api/v2/patients/groups |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [List&lt;PatientsGroupResponse&gt;](Patient-Group-API-Request-Response-Structures#list-of-patientsgroupresponse) |

Returns complete patient group tree along with patients assigned to each group. Result is a list of all top-level groups with members (patients) and subgroups.

## Get Groups Assigned to Particular Patient

| _URL_ | GET https://{{host}}/api/v2/patients/groups |
| --- | --- |
| _Query parameters_ | patientId=&lt;int&gt; |
| _Body_ | no |
| _Result_ | [List&lt;PatientsGroupResponse&gt;](Patient-Group-API-Request-Response-Structures#list-of-patientsgroupresponse) |

Returns a list of groups (at any hierarchy level) assigned to a patient with given _patientId_. No members or subgroups for groups are returned, only the groups themselves.

## Get Particular Patients Group

| _URL_ | GET https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | includeMembers=&lt;bool&gt; (default true) |
| _Body_ | no |
| _Result_ | [PatientsGroupResponse](Patient-Group-API-Request-Response-Structures#patientsgroupresponse) |

Returns a group with specified _groupId_ along with members and subgroups.

## Create or Update Patients Group

| _URL_ | POST https://{{host}}/api/v2/patients/groups <br /> PUT https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | [PatientsGroupRequest](Patient-Group-API-Request-Response-Structures#patientsgrouprequest) |
| _Result_ | [PatientsGroupResponse](Patient-Group-API-Request-Response-Structures#patientsgroupresponse) |

Creates (if groupId==null, for POST only) or updates (if groupId!=null) patients group. May change any parameter of the group, including parent group id, thus changing the groups' hierarchy. Cannot create subgroups.

This method is also able to assign patients to a group (_PatientsIds_ property of the request body), but **it is not recommended**, because it cannot un-assign patients and is inconsistent with hierarchical group structure. Use &quot;_v2/patients/groups/patients_&quot; methods below instead.

Returns updated group definition with complete subtree (_subgroups_ property) and assigned patients (_members_ property).

## Remove Patients Group

| _URL_ | DELETE https://{{host}}/api/v2/patients/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | HTTP response code and string message |

Removes the group with all its subgroups. If a group or any subgroup contains patients, request fails.

## Assign Patients to Groups

| _URL_ | POST https://{{host}}/api/v2/patients/groups/patients <br/> PUT https://{{host}}/api/v2/patients/groups/patients |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] PatientsIds |
| _Result_ | HTTP response code |

**Assigns all specified patients to all specified groups and their parents up to the top-level groups.**

PUT method just adds specified patients to groups; POST completely replaces assigned patients in the groups.

## Remove Patients from Groups

| _URL_ | DELETE https://{{host}}/api/v2/patients/groups/patients |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] PatientsIds |
| _Result_ | HTTP response code |

Removes all specified patients from all specified groups and their subgroups down to the terminal level groups.

PUT method just adds specified patients to groups; POST completely replaces assigned patients in the groups.

# Provider Groups API

**Warning.** _ClinicianId_ in this API is actually _User.UserId_, not _HospitalStaffProfile.StaffId_.

## Get Complete Group Tree

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [List&lt;ClinicianGroupResponse&gt;](Provider-Group-API-Request-Response-Structures#list-of-cliniciangroupresponse) |

Returns complete provider groups tree along with providers assigned to each group. Result is a list of all top-level groups with members (providers) and subgroups.

## Get Groups Assigned to Particular Provider

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups |
| --- | --- |
| _Query parameters_ | clinicianId=&lt;int&gt; |
| _Body_ | no |
| _Result_ | [List&lt;ClinicianGroupResponse&gt;](Provider-Group-API-Request-Response-Structures#list-of-cliniciangroupresponse) |

Returns a list of groups (at any hierarchy level) assigned to a clinician with given _clinicianId_ (which is actually  _userId_ ). No members or subgroups for groups are returned, only the groups themselves.

## Get Particular Providers Group

| _URL_ | GET https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | [ClinicianGroupResponse](Provider-Group-API-Request-Response-Structures#cliniciangroupresponse) |

Returns a group with specified _groupId_ along with members and subgroups.

## Create or Update Providers Group

| _URL_ | POST https://{{host}}/api/v2/clinicians/groups <br /> PUT https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | [ClinicianGroupRequest](Provider-Group-API-Request-Response-Structures#cliniciangrouprequest) |
| _Result_ | [ClinicianGroupResponse](Provider-Group-API-Request-Response-Structures#cliniciangroupresponse) |

Creates (if groupId==null, for POST only) or updates (if groupId!=null) providers group. May change any parameter of the group, including parent group id, thus changing groups' hierarchy. Cannot create subgroups.

This method is also able to assign providers to a group (_ClinicianIds_ is property of the request body), but **it is not recommended**, because it cannot un-assign providers and is inconsistent with hierarchical groups structure. Use &quot;_v2/clinicians/groups/clinicians_&quot; methods below instead.

Returns updated group definition with complete subtree (_subgroups_ property) and assigned providers (_members_ property).

## Remove Providers Group

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | no |
| _Result_ | HTTP response code and string message |

Removes the group with all its subgroups. If a group or any subgroup contains providers, request fails.

## Assign Providers to Groups

| _URL_ | POST https://{{host}}/api/v2/clinicians/groups/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] GroupsIds
int[] ClinicianIds |
| _Result_ | HTTP response code |

**Assigns all specified providers to all specified groups and their parents up to the top level groups.** Group assignment is completely replaced, so providers not in a list are removed from a group.

PUT method just adds specified providers to groups; POST completely replaces assigned providers in the groups.

## Assign Providers to a Group

| _URL_ | PUT https://{{host}}/api/v2/ clinicians/groups/{groupId}/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Assigns all specified providers to a specified group and its parents up to the top level groups.

## Remove Providers from a Group

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId}/clinicians |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Removes all specified providers from a specified group and its subgroups down to the terminal level groups.

## Remove Providers from a Group (obsolete)

| _URL_ | DELETE https://{{host}}/api/v2/clinicians/groups/{groupId}/clinicians/{clinicianId} |
| --- | --- |
| _Query parameters_ | no |
| _Body_ | int[] ClinicianIds |
| _Result_ | HTTP response code |

Removes specified provider from a specified group.

This method is not recommended, because it does not remove provider from subgroups. Use &quot;_v2/clinicians/groups/{groupId}/clinicians_&quot; above instead.