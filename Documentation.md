## User Roles
### admin
Can see, edit and delete everything

### moderator
It is allowed to **create** new events and **publish** events.

### user
Create unlisted events and edit self-created events
(if this event has already been published and the user makes a change, this must be checked beforehand)

### guest
has the same rights as the user, but has to do a no-bot check when filling in a form.
Non-public events are stored in the database, but are not public and must be checked beforehand by a moderator or admin.

---
# Database Models
## User
value           | type     | required           | default | refers to 
--------------- | -------- | ------------------ | ------- | -- 
id              | uuid     | :heavy_check_mark: |         |
name            | string   | :heavy_check_mark: |         |
email           | string   | :heavy_check_mark: |         |
password        | string   | :heavy_check_mark: |         |
rememberMeToken | string   |                    |         |
roleId          | uuid     | :heavy_check_mark: | 'user'  | Role
createdAt       | dateTime |                    |         |
updatedAt       | dateTime |                    |         |

Permission for ...       | guest | user | moderator | admin
------------------------ | ----- | ---- | --------- | -----
see all registered users | :x:   | :x:  | :x:       | :heavy_check_mark:

## Role
value           | type     | required           | refers to |enums
--------------- | -------- | ------------------ | --------- |--
id              | uuid     | :heavy_check_mark: |           |
name            | enum     | :heavy_check_mark: |           |'admin', 'moderator', 'user' string 
createdAt       | dateTime |                    |           | 
updatedAt       | dateTime |                    |           |

## Venue
value       | type     | required           | refers to 
----------- | -------- | ------------------ | --------- 
id          | uuid     | :heavy_check_mark: | 
name        | string   | :heavy_check_mark: |   
description | string   |                    | 
street      | string   | :heavy_check_mark: |
streetNumber| string   | :heavy_check_mark: |
postCode    | string   | :heavy_check_mark: |
city        | string   | :heavy_check_mark: |
url         | string   |                    |
capacity    | number   |                    |
createdAt   | dateTime |                    |
updatedAt   | dateTime |                    |

### Permissions
permission for | guest            | user             | moderator         | admin
-------------- | ---------------- | ---------------- | ----------------- | -----
Read           |:heavy_check_mark:|:heavy_check_mark:| :heavy_check_mark:| :heavy_check_mark:
Create         | :x:              | :x:              | :heavy_check_mark:| :heavy_check_mark:
Update         | :x:              | :x:              | :heavy_check_mark:| :heavy_check_mark:
Delete         | :x:              | :x:              | :heavy_check_mark:| :heavy_check_mark:
 
## Event
value              | type     | required           | refers to 
------------------ | -------- | ------------------ | --------- 
id                 | uuid     | :heavy_check_mark: | 
title              | string   | :heavy_check_mark: |   
description        | string   |                    | 
headliner          | uuid     | :heavy_check_mark: | Artist (hasOne) 
support            | uuid     |                    | Artist (manyToMany)?
date               | dateTime | :heavy_check_mark: | 
cover              | attatc   |                    |
prePayment         | string   |                    |
boxOffice          | string   |                    |
venueId            | uuid     |                    | venue (hasOne)
alternativeAddress | string   |                    |
creatorEmail       | string   |                    | user (hasOne)
eventLinks              | string   |                    |
createdAt          | dateTime |                    |
updatedAt          | dateTime |                    |

### Permissions
permission for              | guest | user    | moderator | admin
--------------------------- | ----- | ------- | --------- | -----
**Non-public event**        | | | |
Create with Captcha procedure| ✅    | :x:    | :x:       | :x: 
Create                      | :x:    | ✅     | :x:       | :x: 
Update created event        |  ✅    | ✅     | :x:       | :x: 
Update/Publish              | :x:    | :x:    | ✅        | ✅
Delete                      | :x:    | :x:   |   ✅       | ✅
Delete created event        |  ✅    | ✅     | ✅         |✅
**public event**            | | | |
read all                    | ✅     | ✅      | ✅        | ✅
create                      | :x:    | :x:    | ✅        | ✅
update                      | :x:    | :x:    | ✅        | ✅
delete                      | :x:    | :x:    | ✅        | ✅

## Artist
value       | type     | required           | refers to 
----------- | -------- | ------------------ | --------- 
id          | uuid     | :heavy_check_mark: | 
name        | string   | :heavy_check_mark: |   
description | string   |                    | 
genres      | string   | :heavy_check_mark: |
links       | string   |                    |
logo        | attatc   |                    |
members     | string   |                    |
musicLabel  | string   |                    |
createdAt   | dateTime |                    |
updatedAt   | dateTime |                    |

### Permissions
permission for              | guest | user    | moderator | admin
--------------------------- | ----- | ------- | --------- | -----
read all                    | ✅     | ✅      | ✅        | ✅
create                      | :x:    | :x:    | ✅        | ✅
update                      | :x:    | :x:    | ✅        | ✅
delete                      | :x:    | :x:    | ✅        | ✅