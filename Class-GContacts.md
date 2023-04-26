<a name="gcontacts"></a>
Full name:     **\SKien\Google\GContacts**    

---

**Class to manage the contacts of a google account.**

This class encapsulates the following Google People API resources:
 - people
 - people.connections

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
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people">https://developers.google.com/people/api/rest/v1/people</a> 
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people.connections">https://developers.google.com/people/api/rest/v1/people.connections</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="contacts">`CONTACTS`|full access to the users contacts|
|<a name="contacts_readonly">`CONTACTS_READONLY`|readonly access to the users contacts|
|<a name="contacts_other_readonly">`CONTACTS_OTHER_READONLY`|readonly access to the users other contacts|
|<a name="so_last_modified_ascending">`SO_LAST_MODIFIED_ASCENDING`|Sort people by when they were changed; older entries first.|
|<a name="so_last_modified_descending">`SO_LAST_MODIFIED_DESCENDING`|Sort people by when they were changed; newer entries first.|
|<a name="so_first_name_ascending">`SO_FIRST_NAME_ASCENDING`|Sort people by first name.|
|<a name="so_last_name_ascending">`SO_LAST_NAME_ASCENDING`|Sort people by last name.|
|<a name="def_detail_person_fields">`DEF_DETAIL_PERSON_FIELDS`|the default personFields for detail view|
|<a name="def_list_person_fields">`DEF_LIST_PERSON_FIELDS`|the default personFields for detail view|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance an pass the clinet for the requests.|
| [addPersonFields](#addpersonfields) |Add personFields/readMask for next request.|
| [createContact](#createcontact) |Creates a new contact.|
| [deleteContact](#deletecontact) |Delete the requested contact.|
| [deleteContactPhoto](#deletecontactphoto) |Delete contact photo for given contact.|
| [getContact](#getcontact) |Get the contact specified by its resourceName.|
| [list](#list) |Get the whole contact list.|
| [search](#search) |Search within the contacts.|
| [setContactPhoto](#setcontactphoto) |Set contact photo from base64 encoded image data.|
| [setContactPhotoFile](#setcontactphotofile) |Set contact photo from image file.|
| [setContactStarred](#setcontactstarred) |Set or unset the 'starred' mark for the specified contact.|
| [setPageSize](#setpagesize) |Set the pagesize for reading lists.|
| [updateContact](#updatecontact) |Updates an existing contact specified by resourceName.|

## Methods

### __construct
Create instance an pass the clinet for the requests.

```php
public GContacts::__construct(\SKien\Google\GClient $oClient)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oClient` | **\SKien\Google\GClient** |  |


[[go to top]](#gcontacts)

---
### addPersonFields
Add personFields/readMask for next request.

```php
public GContacts::addPersonFields(mixed $fields) : void

```
Can be called multiple and/or by passing an array of personFields. All
const `GContact::PF_xxxx` can be specified.
If no personFields specified before an API call, as default setting
- `self::DEF_DETAIL_PERSON_FIELDS` for the getContact() and
- `self::DEF_LIST_PERSON_FIELDS` for the list() and search() call is used

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fields` | **mixed** |  |


[[go to top]](#gcontacts)

---
### createContact
Creates a new contact.

```php
public GContacts::createContact(\SKien\Google\GContact $oContact) : \SKien\Google\GContact|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oContact` | **\SKien\Google\GContact** |  |

**Return Type:** *\SKien\Google\GContact|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/createContact">https://developers.google.com/people/api/rest/v1/people/createContact</a> 

[[go to top]](#gcontacts)

---
### deleteContact
Delete the requested contact.

```php
public GContacts::deleteContact(string $strResourceName) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/deleteContact">https://developers.google.com/people/api/rest/v1/people/deleteContact</a> 

[[go to top]](#gcontacts)

---
### deleteContactPhoto
Delete contact photo for given contact.

```php
public GContacts::deleteContactPhoto(string $strResourceName) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/deleteContactPhoto">https://developers.google.com/people/api/rest/v1/people/deleteContactPhoto</a> 

[[go to top]](#gcontacts)

---
### getContact
Get the contact specified by its resourceName.

```php
public GContacts::getContact(string $strResourceName) : \SKien\Google\GContact|false

```
Note that only the person fields specified with `addPersonFields()` are included
in the result.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |

**Return Type:** *\SKien\Google\GContact|false*



**See Also:**
- [\SKien\Google\GContact::addPersonFields()](Class-GContact#addpersonfields)
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/get">https://developers.google.com/people/api/rest/v1/people/get</a> 

[[go to top]](#gcontacts)

---
### list
Get the whole contact list.

```php
public GContacts::list(string $strSortOrder = self::SO_LAST_NAME_ASCENDING, string $strGroupResourceName = '') : array|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSortOrder` | **string** | one of the self::SO_xxx constants |
| `strGroupResourceName` | **string** |  |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people.connections/list">https://developers.google.com/people/api/rest/v1/people.connections/list</a> 

[[go to top]](#gcontacts)

---
### search
Search within the contacts.

```php
public GContacts::search(string $strQuery) : array|false

```
The query matches on a contact's `names`, `nickNames`, `emailAddresses`,
`phoneNumbers`, and `organizations` fields. The search for phone numbers only
works, if leading '+' and contained '(', ')' or spaces are omitted in the query!
The query is used to match <b>prefix</B> phrases of the fields on a person.
For example, a person with name "foo name" matches queries such as "f", "fo",
"foo", "foo n", "nam", etc., but not "oo n".
> <b>Note:</b>
> The count of contacts, the search request returns is limitetd to the
> pageSize (which is limited itself to max. 30 at all). If there are
> more contacts in the list that matches the query, unfortunately NO
> further information about that additional contacts - and how many - are
> available!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strQuery` | **string** | the query to search for |

**Return Type:** *array|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/searchContacts">https://developers.google.com/people/api/rest/v1/people/searchContacts</a> 

[[go to top]](#gcontacts)

---
### setContactPhoto
Set contact photo from base64 encoded image data.

```php
public GContacts::setContactPhoto(string $strResourceName, string $blobPhoto) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |
| `blobPhoto` | **string** | base64 encoded image |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/updateContactPhoto">https://developers.google.com/people/api/rest/v1/people/updateContactPhoto</a> 

[[go to top]](#gcontacts)

---
### setContactPhotoFile
Set contact photo from image file.

```php
public GContacts::setContactPhotoFile(string $strResourceName, string $strFilename) : bool

```
Supported types are JPG, PNG, GIF and BMP.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |
| `strFilename` | **string** |  |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/updateContactPhoto">https://developers.google.com/people/api/rest/v1/people/updateContactPhoto</a> 

[[go to top]](#gcontacts)

---
### setContactStarred
Set or unset the 'starred' mark for the specified contact.

```php
public GContacts::setContactStarred(string $strResourceName, bool $bSetStarred = true) : bool

```
The 'starred' mark just means, the contact belongs to the system group `contactGroups/starred`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |
| `bSetStarred` | **bool** |  |

**Return Type:** *bool*



**See Also:**
- [\SKien\Google\GContactGroups::addContactsToGroup()](Class-GContactGroups#addcontactstogroup)
- [\SKien\Google\GContactGroups::removeContactsFromGroup()](Class-GContactGroups#removecontactsfromgroup)

[[go to top]](#gcontacts)

---
### setPageSize
Set the pagesize for reading lists.

```php
public GContacts::setPageSize(int $iPageSize) : void

```
May be limited to the max. pgaesize for the request.
- contact list: max. pagesize is 1000
- search: max. pagesize is 30

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iPageSize` | **int** |  |


[[go to top]](#gcontacts)

---
### updateContact
Updates an existing contact specified by resourceName.

```php
public GContacts::updateContact(string $strResourceName, \SKien\Google\GContact $oContact) : \SKien\Google\GContact|false

```
To prevent the user from data loss, this request fails with an 400 response
code, if the contact has changed on the server, since it was loaded.
Reload the data from the server and make the changes again!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResourceName` | **string** |  |
| `oContact` | **\SKien\Google\GContact** |  |

**Return Type:** *\SKien\Google\GContact|false*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people/updateContact">https://developers.google.com/people/api/rest/v1/people/updateContact</a> 

[[go to top]](#gcontacts)

---

