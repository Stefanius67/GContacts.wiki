<a name="gcontact"></a>
Full name:     **\SKien\Google\GContact**    

---

### This class represents one single contact/person within the google contacts.




**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people#Person">https://developers.google.com/people/api/rest/v1/people#Person</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="pf_addresses">`PF_ADDRESSES`|array of all available addresses|
|<a name="pf_age_ranges">`PF_AGE_RANGES`|array of the persons age ranges: one of the self::AR_xxx constants|
|<a name="pf_biographies">`PF_BIOGRAPHIES`|array - singleton with the biographie (usually simply containes the notes to a person)|
|<a name="pf_birthdays">`PF_BIRTHDAYS`|array - singleton containing the birthday|
|<a name="pf_calendar_urls">`PF_CALENDAR_URLS`|array with a person's calendar URLs.|
|<a name="pf_client_data">`PF_CLIENT_DATA`|array with arbitrary client data that is populated by clients|
|<a name="pf_cover_photos">`PF_COVER_PHOTOS`|Array with a person's cover photos. A large image shown on the person's profile page|
|<a name="pf_email_addresses">`PF_EMAIL_ADDRESSES`|Array with a person's email addresses|
|<a name="pf_events">`PF_EVENTS`|Array with events related to the person|
|<a name="pf_external_ids">`PF_EXTERNAL_IDS`|Array of identifiers from external entities related to the person|
|<a name="pf_genders">`PF_GENDERS`|Array - singleton contains the gender of the person (male, female, unspecified, userdefined)|
|<a name="pf_im_clients">`PF_IM_CLIENTS`|Array with the person's instant messaging clients|
|<a name="pf_interests">`PF_INTERESTS`|Array with the person's insterests|
|<a name="pf_locales">`PF_LOCALES`|Array with the person's locale preferences (IETF BCP 47 language tag)|
|<a name="pf_locations">`PF_LOCATIONS`|Array with the person's locations|
|<a name="pf_memberships">`PF_MEMBERSHIPS`|Array containing the person's memberships to groups|
|<a name="pf_metadata">`PF_METADATA`|The metadata about a person|
|<a name="pf_misc_keywords">`PF_MISC_KEYWORDS`|Array with miscellaneous keywords to the person|
|<a name="pf_names">`PF_NAMES`|Array - singleton containuing all names (except nicknames) of the person|
|<a name="pf_nicknames">`PF_NICKNAMES`|Array with the person's nicknames|
|<a name="pf_occupations">`PF_OCCUPATIONS`|Array with the person's occupations|
|<a name="pf_organizations">`PF_ORGANIZATIONS`|Array with the person's past or current organizations. Overlapping date ranges are permitted|
|<a name="pf_phone_numbers">`PF_PHONE_NUMBERS`|Array containing all of the person's phone numbers|
|<a name="pf_photos">`PF_PHOTOS`|Array with the person's photos. Pictures shown next to the person's name|
|<a name="pf_relations">`PF_RELATIONS`|Array with the person's relations to another person.|
|<a name="pf_sip_addresses">`PF_SIP_ADDRESSES`|Array with a person's SIP addresses. Session Initial Protocol addresses are used for
 VoIP communications to make voice or video calls over the internet.|
|<a name="pf_skills">`PF_SKILLS`|Array containing the skills that the person has.|
|<a name="pf_urls">`PF_URLS`|Array with the person's associated URLs. (Homepage, work, blog, ...)|
|<a name="pf_user_defined">`PF_USER_DEFINED`|Arbitrary user data that is populated by the end users|
|<a name="ar_unspecified">`AR_UNSPECIFIED`|Age range unspecified|
|<a name="ar_less_than_eighteen">`AR_LESS_THAN_EIGHTEEN`|Age range: Younger than eighteen.|
|<a name="ar_eighteen_to_twenty">`AR_EIGHTEEN_TO_TWENTY`|Age range: Between eighteen and twenty.|
|<a name="ar_twenty_one_or_older">`AR_TWENTY_ONE_OR_OLDER`|Age range: Twenty-one and older.|
|<a name="dt_string">`DT_STRING`|Date type: string|
|<a name="dt_unix_timestamp">`DT_UNIX_TIMESTAMP`|Date type: unix timestamp|
|<a name="dt_object">`DT_OBJECT`|Date type: DateTime - Object|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) ||
| [belongsToGroup](#belongstogroup) |Checks, if current contact belongs to requested contact group.|
| [createEmpty](#createempty) |Create a template object with an empty element for each requested personField - section.|
| [fromArray](#fromarray) |Create a instance from a array.|
| [fromJSON](#fromjson) |Create a instance from a fetched JSON contact.|
| [getDateOfBirth](#getdateofbirth) |Get date of birth.|
| [getDisplayName](#getdisplayname) ||
| [getLastModified](#getlastmodified) |Get last modification timestamp.|
| [getPrimaryItemIndex](#getprimaryitemindex) |Get the index of the primary item of the given personFields.|
| [getResourceName](#getresourcename) ||
| [isPrimaryItem](#isprimaryitem) |Checks, if given item is marked as primary item.|
| [isStarred](#isstarred) |Checks, if current contact is starred.|
| [setDateOfBirth](#setdateofbirth) |Set date of birth.|
| [setMetaData](#setmetadata) |Set the meta data for the contact.|
| [setPrimaryItem](#setprimaryitem) |Set the primary item for the given personFields.|

## Methods

### __construct



```php
public GContact::__construct(array $aData = null)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aData` | **array**  |  |


[[go to top]](#gcontact)

---
### belongsToGroup
Checks, if current contact belongs to requested contact group.


```php
public GContact::belongsToGroup(string $strGroupResourceName) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGroupResourceName` | **string**  |  |

**Return Type:** *bool*



[[go to top]](#gcontact)

---
### createEmpty
Create a template object with an empty element for each requested personField - section.


```php
public static GContact::createEmpty(string[] $aPersonFields = null) : \SKien\Google\GContact

```
Adds empty metadata to the object.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aPersonFields` | **string[]**  |  |

**Return Type:** *\SKien\Google\GContact*



[[go to top]](#gcontact)

---
### fromArray
Create a instance from a array.


```php
public static GContact::fromArray(array $aData) : \SKien\Google\GContact

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aData` | **array**  |  |

**Return Type:** *\SKien\Google\GContact*



[[go to top]](#gcontact)

---
### fromJSON
Create a instance from a fetched JSON contact.


```php
public static GContact::fromJSON(string $strJSON, string[] $aPersonFields = null) : \SKien\Google\GContact

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strJSON` | **string**  |  |
| `aPersonFields` | **string[]**  |  |

**Return Type:** *\SKien\Google\GContact*



[[go to top]](#gcontact)

---
### getDateOfBirth
Get date of birth.


```php
public GContact::getDateOfBirth(int $iType = self::DT_STRING, string $strFormat = 'Y-m-d') : string|int|\DateTime|null

```
The return type can be specified in the `$iType`parameter: <ul>
<li><b> self::DT_STRING (default):</b> Date as String in f´the format set with `$strFormat`param (default = 'Y-m-d') </li>
<li><b> self::DT_UNIX_TIMESTAMP:</b> Date as unix timestamp</li>
<li><b> self::DT_OBJECT:</b> Date as DateTime object </li></ul>

if the property is not set in the contact method returns: <ul>
<li><b> self::DT_STRING:</b> empty string </li>
<li><b> self::DT_UNIX_TIMESTAMP:</b> integer 0</li>
<li><b> self::DT_OBJECT:</b> null </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iType` | **int**  | self::DT_STRING (default), self::DT_UNIX_TIMESTAMP or self::DT_OBJECT |
| `strFormat` | **string**  | Date format compliant to DateTime::format() (default 'Y-m-d') |

**Return Type:** *string|int|\DateTime|null*



**See Also:**
- <a target="_blank" href="https://datatracker.ietf.org/doc/html/rfc2426#section-3.1.5">https://datatracker.ietf.org/doc/html/rfc2426#section-3.1.5</a> 
- <a target="_blank" href="https://www.php.net/manual/en/datetime.format.php">https://www.php.net/manual/en/datetime.format.php</a> 

[[go to top]](#gcontact)

---
### getDisplayName



```php
public GContact::getDisplayName() : string

```



**Return Type:** *string*



[[go to top]](#gcontact)

---
### getLastModified
Get last modification timestamp.


```php
public GContact::getLastModified(string $strTimezone = null) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTimezone` | **string**  | valid timezone |

**Return Type:** *int*

unixtimestamp of last modification

[[go to top]](#gcontact)

---
### getPrimaryItemIndex
Get the index of the primary item of the given personFields.


```php
public GContact::getPrimaryItemIndex(string $strPersonFields) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPersonFields` | **string**  |  |

**Return Type:** *int*

$iPrimaryIndex   -1 if no items found or no item marked as primary

**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people#fieldmetadata">https://developers.google.com/people/api/rest/v1/people#fieldmetadata</a> 

[[go to top]](#gcontact)

---
### getResourceName



```php
public GContact::getResourceName() : string

```



**Return Type:** *string*



[[go to top]](#gcontact)

---
### isPrimaryItem
Checks, if given item is marked as primary item.


```php
public GContact::isPrimaryItem(array $aItem) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aItem` | **array**  |  |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people#fieldmetadata">https://developers.google.com/people/api/rest/v1/people#fieldmetadata</a> 

[[go to top]](#gcontact)

---
### isStarred
Checks, if current contact is starred.


```php
public GContact::isStarred() : bool

```
The property 'starred' just means, the contact belongs to the system
group ´contactGroups/starred´.


**Return Type:** *bool*



[[go to top]](#gcontact)

---
### setDateOfBirth
Set date of birth.


```php
public GContact::setDateOfBirth(string|int|\DateTime $DateOfBirth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `DateOfBirth` | **string &#124; int &#124; \DateTime**  | can be string (format YYYY-MM-DD), int (unixtimestamp) or DateTime - object |


[[go to top]](#gcontact)

---
### setMetaData
Set the meta data for the contact.


```php
public GContact::setMetaData(string $strType, string $strID, string $strETag) : void

```
The server returns a 400 error if person.metadata.sources is not specified
for a contact to be updated or if there is no contact source.
The server returns a 400 error with reason "failedPrecondition" if
person.metadata.sources.etag is different than the contact's etag, which
indicates the contact has changed since its data was read. In this case,
clients should fetch the latest changes and merge their updates.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strType` | **string**  |  |
| `strID` | **string**  |  |
| `strETag` | **string**  |  |


[[go to top]](#gcontact)

---
### setPrimaryItem
Set the primary item for the given personFields.


```php
public GContact::setPrimaryItem(string $strPersonFields, int $iPrimary) : void

```
Reset the primary marker for all other items in the same array.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPersonFields` | **string**  |  |
| `iPrimary` | **int**  |  |


**See Also:**
- <a target="_blank" href="https://developers.google.com/people/api/rest/v1/people#fieldmetadata">https://developers.google.com/people/api/rest/v1/people#fieldmetadata</a> 

[[go to top]](#gcontact)

---

