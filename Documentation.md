## User Roles
- [admin](#admin)
- [moderator](#moderator)
- [user](#user)
- [guest](#guest)

Authorization for ...    | guest | user | moderator | admin
------------------------ | ----- | ---- | --------- | -----
**EVENT**                |       |      |           | 
create an [None public Event](#Non_List_Event) with confirmation of a Captcha procedure | ✅ | - | - | - 
create an [None public Event](#Non_List_Event) | ❌ | ✅ | - | - 
create/update an event | ❌ | ❌ | ✅ | ✅
publish an [None public Event](#Non_List_Event) | ❌ | ❌ | ✅ | ✅
**VENUE** | | | |
Read | | | |
Create | ❌ | ❌ | ✅ | ✅
Update | ❌ | ❌ | ✅ | ✅
delete a venue | ❌ | ❌ | ❌ | ✅
**USERS** | | | |
see all registered users | ❌ | ❌ | ❌ | ✅

### admin
Can see, edit and delete everything

### moderator
It is allowed to **create** new events and **publish** events.

### user
Create unlisted events and edit self-created events
(if this event has already been published and the user makes a change, this must be checked beforehand)

### guest
has the same rights as the user, but has to do a no bot check when filling in a form.
Non-public events are stored in the database, but are not public and must be checked beforehand by a moderator or admin.

---
# Database Models
## User
value           | type     | required         | refers to 
--------------- | -------- | ---------------- | --------- 
id              | uuid     | :heavy_check_mark: | 
email           | string   | :heavy_check_mark: |   
password        | string   | :heavy_check_mark: | 
rememberMeToken | string   |                    |
createdAt       | dateTime |                    |
updatedAt       | dateTime |                    |

## Venue
value       | type     | required           | refers to 
----------- | -------- | ------------------ | --------- 
id          | uuid     | :heavy_check_mark: | 
name        | string   | :heavy_check_mark: |   
description | string   |                    | 
street      | string   |                    |
streetNumber| string   |                    |
postCode    | string   |                    |
city        | string   |                    |
url         | string   |                    |
createdAt   | dateTime |                    |
updatedAt   | dateTime |                    |
 
## Event
value              | type     | required           | refers to 
------------------ | -------- | ------------------ | --------- 
id                 | uuid     | :heavy_check_mark: | 
title              | string   | :heavy_check_mark: |   
description        | string   |                    | 
cover              | attatc   |                    |
prePayment         | string   |                    |
boxOffice          | string   |                    |
venueId            | string   |                    | venue (hasOne)
alternativeAddress | string   |                    |
creatorEmail       | string   |                    | user (hasOne)
links              | string   |                    |
createdAt          | dateTime |                    |
updatedAt          | dateTime |                    |