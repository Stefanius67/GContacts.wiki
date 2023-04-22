<a name="gcontactgroups"></a>
Full name:     **\SKien\Google\GContactGroups**    

---

### Class to manage the contact groups of a google account.

This class encapsulates the following Google People API resources:
 - contactGroups
 - contactGroups.members

If one of the methods that calls the google API fails (if it returns `false`),
the last responsecode and furter informations can be retrieved through
following methods of the `GClient` instance this object was created with:
 - `$oClient->getLastResponseCode()`
 - `$oClient->getLastError()`
 - `$oClient->getLastStatus()`


**See Also:**
- [\SKien\Google\GClient::getLastResponseCode()](Class-GClient#getlastresponsecode)
- [\SKien\Google\GClient::getLastError()](Class-GClient#getlasterror)
- [\SKien\Google\GClient::getLastStatus()](Class-GClient#getlaststatus)
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups">https://developers.google.com/people/api/rest/v1/contactGroups</a> 
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups.members">https://developers.google.com/people/api/rest/v1/contactGroups.members</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="gf_client_data">`GF_CLIENT_DATA`|The group's client data|
|<a name="gf_group_type">`GF_GROUP_TYPE`|The contact group type|
|<a name="gf_member_count">`GF_MEMBER_COUNT`|The total number of contacts in the group irrespective of max members in specified in the request|
|<a name="gf_metadata">`GF_METADATA`|The metadata about a contact group|
|<a name="gf_name">`GF_NAME`|name, formattedName, resourceName|
|<a name="gt_all_contact_groups">`GT_ALL_CONTACT_GROUPS`|All available contact groups (User- and system groups)|
|<a name="gt_user_contact_groups">`GT_USER_CONTACT_GROUPS`|User defined contact group|
|<a name="gt_system_contact_groups">`GT_SYSTEM_CONTACT_GROUPS`|System defined contact group|
|<a name="data_list">`DATA_LIST`|full data list|
|<a name="res_list">`RES_LIST`|list as associative array resourceName -> groupName|
|<a name="grp_starred">`GRP_STARRED`|system group 'starred'|
|<a name="grp_chat_buddies">`GRP_CHAT_BUDDIES`|system group 'chatBuddies'|
|<a name="grp_all">`GRP_ALL`|system group 'all'|
|<a name="grp_my_contacts">`GRP_MY_CONTACTS`|system group 'myContacts'|
|<a name="grp_friends">`GRP_FRIENDS`|system group 'friends'|
|<a name="grp_family">`GRP_FAMILY`|system group 'family'|
|<a name="grp_coworkers">`GRP_COWORKERS`|system group 'coworkers'|
|<a name="grp_blocked">`GRP_BLOCKED`|system group 'blocked'|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create an instance and pass the client to use for the API requests.|
| [addContactsToGroup](#addcontactstogroup) |Add one or more contacts to the specified group.|
| [addGroupFields](#addgroupfields) |Add groupFields for next request.|
| [createGroup](#creategroup) |Create a new contact group.|
| [deleteGroup](#deletegroup) |Delete the contact group specified by the resourceName.|
| [getGroup](#getgroup) |Get whole group information.|
| [getGroupResourceName](#getgroupresourcename) |Get the resourceName for a named contact group.|
| [list](#list) |Get the whole list of the contact groups.|
| [removeContactsFromGroup](#removecontactsfromgroup) |Remove one or more contacts from the specified group.|
| [setPageSize](#setpagesize) |Set the pagesize for reading lists.|
| [updateGroup](#updategroup) |Update the groupName for the group specified by the resourceName.|

## Methods

### __construct
Create an instance and pass the client to use
for the API requests.


```php
public GContactGroups::__construct(\SKien\Google\GClient $oClient)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oClient` | **\SKien\Google\GClient**  |  |


[[go to top]](#gcontactgroups)

---
### addContactsToGroup
Add one or more contacts to the specified group.


```php
public GContactGroups::addContactsToGroup(string $strGroupResourceName, string[] $aContactResourceNames) : array|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupResourceName` | **string**  |  |
| `aContactResourceNames` | **string[]**  |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups.members/modify">https://developers.google.com/people/api/rest/v1/contactGroups.members/modify</a> 

[[go to top]](#gcontactgroups)

---
### addGroupFields
Add groupFields for next request.


```php
public GContactGroups::addGroupFields(mixed $fields) : void

```
Can be called multiple and/or by passing an array of groupFields. All
const `self::GF_xxxx` can be specified.
Normally the groupFields parameter is left blank, which means that
all groupFields except `GF_CLIENT_DATA` are taken into account.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fields` | **mixed**  |  |


[[go to top]](#gcontactgroups)

---
### createGroup
Create a new contact group.


```php
public GContactGroups::createGroup(string $strGroupName) : array|false

```
The name must be unique to the users contact groups. Attempting to create
a group with a duplicate name results in a 409 response code.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupName` | **string**  |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups/create">https://developers.google.com/people/api/rest/v1/contactGroups/create</a> 

[[go to top]](#gcontactgroups)

---
### deleteGroup
Delete the contact group specified by the resourceName.


```php
public GContactGroups::deleteGroup(string $strResourceName, bool $bDeleteContacts = false) : bool

```
If the param `$bDeleteContacts` is set to true, ALL contacts that are asigned to
the group to delete will be <b>deleted</b> to!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string**  |  |
| `bDeleteContacts` | **bool**  | set to true, if all groupmembers should be deleted |

**Return Type:** *bool*

true on success, false on error.

**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups/delete">https://developers.google.com/people/api/rest/v1/contactGroups/delete</a> 

[[go to top]](#gcontactgroups)

---
### getGroup
Get whole group information.


```php
public GContactGroups::getGroup(string $strResourceName, int $iMaxMembers) : array|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string**  |  |
| `iMaxMembers` | **int**  |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups/get">https://developers.google.com/people/api/rest/v1/contactGroups/get</a> 
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups#ContactGroup">https://developers.google.com/people/api/rest/v1/contactGroups#ContactGroup</a> 

[[go to top]](#gcontactgroups)

---
### getGroupResourceName
Get the resourceName for a named contact group.


```php
public GContactGroups::getGroupResourceName(string $strGroupName) : string|false

```
If no group with requested name found, the method will return
an empty string.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupName` | **string**  |  |

**Return Type:** *string|false*

resourceName or false in case of an error

[[go to top]](#gcontactgroups)

---
### list
Get the whole list of the contact groups.


```php
public GContactGroups::list(string $strGroupType = self::GT_ALL_CONTACT_GROUPS, int $iListType = self::RES_LIST) : array|false

```
The type of the groups to list (All, User or System) can be specified by the
`$strGroupType` parameter.  <br/><br/>
The content of the result array can be specified with the `$iListType` parameter.
- `self::RES_LIST`:    all groups as associative array `ressourceName` -> `groupName`.
- `self::DATA_LIST`:   an array of all ContactGroup - objects.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupType` | **string**  | use one of the `self::GT_xxx` constants |
| `iListType` | **int**  | content of the result array (`self::RES_LIST` or `self::DATA_LIST`) |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups/list">https://developers.google.com/people/api/rest/v1/contactGroups/list</a> 
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups#ContactGroup">https://developers.google.com/people/api/rest/v1/contactGroups#ContactGroup</a> 

[[go to top]](#gcontactgroups)

---
### removeContactsFromGroup
Remove one or more contacts from the specified group.


```php
public GContactGroups::removeContactsFromGroup(string $strGroupResourceName, string[] $aContactResourceNames) : array|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupResourceName` | **string**  |  |
| `aContactResourceNames` | **string[]**  |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups.members/modify">https://developers.google.com/people/api/rest/v1/contactGroups.members/modify</a> 

[[go to top]](#gcontactgroups)

---
### setPageSize
Set the pagesize for reading lists.


```php
public GContactGroups::setPageSize(int $iPageSize) : void

```
May be limited to the max. pagesize for the request.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iPageSize` | **int**  |  |


[[go to top]](#gcontactgroups)

---
### updateGroup
Update the groupName for the group specified by the resourceName.


```php
public GContactGroups::updateGroup(string $strResourceName, string $strGroupName) : array|false

```
The new name must be unique to the users contact groups. Attempting to rename
a group with a duplicate name results in a 409 response code.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string**  |  |
| `strGroupName` | **string**  |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/contactGroups/update">https://developers.google.com/people/api/rest/v1/contactGroups/update</a> 

[[go to top]](#gcontactgroups)

---

