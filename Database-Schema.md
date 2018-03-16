
***
<a href="https://user-images.githubusercontent.com/11580217/37501298-ee61d150-288a-11e8-8752-5513a17277c5.png"><img src="https://user-images.githubusercontent.com/11580217/37501298-ee61d150-288a-11e8-8752-5513a17277c5.png" alt="full" border="0"></a>
###   Database UML Diagram - click image to view full size

***
PK = Primary Key 

FK = Foreign Key

***


### - users table -

The user table will store all information on any user that has registered for the epl.

| Key | Attribute Name | Data Type | Restriction | Attribute Description |
| --- | -------------- | --------- | ----------- | --------------------- |
| PK | badge | String | Not Null |  User's badge # |
|  | first | String | Not Null | User's first name |
|  | last | String | Not Null | User's last name |
|  | email | String | Not Null, Unique | User's email |
|  | phone | String | Not Null | User's phone # |
|  | signature | String | Not Null | User's signature for liability form | 
|  | ecSignature | String | Default Null | Optional parent/guardian signature |
|  | ecName | String | Not Null | Emergency contact name |
|  | ecRel | String | Not Null | Emergency contact relationship |
|  | ecPhone | String | Not Null | Emergency contact phone # |
|  | status | String | Not Null | user/manager/admin |
|  | confirmation | Boolean | Default false | Registration application approval | 
|  | password | String | Default Null | Admin password (hash + salted) |
|  | mailingList | Boolean | Default false | User's status for wanting to receive notifications from the epl  |
|  | loggedIn | Boolean | Default false | User's logged in status to the epl |
|  | createdAt | Date | Default Date.Now | Date for when the user registered to the epl | 
|  | updatedAt | Date | Default Date.now | Date for the most recent update to a user's account |

***

### - machines table - 

The machine table will store all data related to a station in the lab.

| Key | Attribute Name | Data Type | Restriction | Attribute Description |
| --- | -------------- | --------- | ----------- | --------------------- |
| PK | sId | String | Not Null | Station id # |
|  | name | String | Not Null | Station name |
|  | description | String | Not Null | Description of the station |
|  | registered | Boolean | Default false | Indicated whether or not an admin has approved the machine for the lab |
|  | createdAt | Date | Default Date.Now | Date for when the machine was first identified |
|  | UpdatedAt | Date | Default Date.Now | Date for the most recent update to the machines account |
|  | certCN | String | Not Null  | HTTPS certification |

***
### - privileges table - 

The privileges table will store any user with privileges to use any station in the lab.

| Key | Attribute Name | Data Type | Restriction | Attribute Description |
| --- | -------------- | --------- | ----------- | --------------------- |
| PK | id | Int | Auto Increment | Unique id field |
| FK | badge | String | Not Null, Delete Cascade | The user's badge # with a privilege to use a unique station id |
| FK | sId | String | Not Null, Delete Cascade | The station id # which will grant a user access to said station |
|  | createdAt | Date | Default Date.Now | Date for when the user was granted permissions to use a station |
|  | UpdatedAt | Date | Default Date.Now | Date for the most recent update to a users permissions to a station |

***
### - logs table - 

The logs table will store all the activity within the lab.

| Key | Attribute Name | Data Type | Restriction | Attribute Description |
| --- | -------------- | --------- | ----------- | --------------------- |
| PK | id | Int | Auto Increment | Unique id field |
|  | eventClass | String | Not Null | Title of the event type |
|  | entity | String | Not Null, Default "n/a" | Who, or what, caused the event |
|  | event | String | Default Null | Description of the event |
|  | eventDate | Date | Default Date.Now | Date for the event |

***
