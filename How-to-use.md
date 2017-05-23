The DeviceHive Server is the central part of the framework which allows different components to interact with each other. The API provides access to information about registered components in the system, and allows them to exchange messages in real time.

## Contents
- [Metadata](#metadata)
  * [User](#user)
    + [Resource Representation](#resource-representation)
    + [Create user](#create-user)
    + [List users](#list-users)
    + [Get current user](#get-current-user)
    + [Update current user](#update-current-user)
    + [Get user](#get-user)
    + [Update user](#update-user)
    + [Delete user](#delete-user)
    + [Get user's network](#get-user-s-network)
    + [Assign network](#assign-network)
    + [Unassign network](#unassign-network)
  * [Network](#network)
    + [Resource Representation](#resource-representation-1)
    + [Create network](#create-network)
    + [List networks](#list-networks)
    + [Get network](#get-network)
    + [Update network](#update-network)
    + [Delete network](#delete-network)
  * [Device](#device)
    + [Resource Representation](#resource-representation-2)
    + [List devices](#list-devices)
    + [Get device](#get-device)
    + [Register device](#register-device)
    + [Delete device](#delete-device)
    + [Get device's equipment](#get-device-s-equipment)
    + [Get current state of equipment](#get-current-state-of-equipment)
  * [Device Class](#device-class)
    + [Resource Representation](#resource-representation-3)
    + [Create device class](#create-device-class)
    + [List device classes](#list-device-classes)
    + [Create equipment](#create-equipment)
    + [Get equipment](#get-equipment)
    + [Update equipment](#update-equipment)
    + [Delete equipment](#delete-equipment)
    + [Get device class](#get-device-class)
    + [Update device class](#update-device-class)
    + [Update device class](#update-device-class-1)
  * [JwtToken](#jwttoken)
    + [Resource Representation](#resource-representation-4)
    + [JwtPayload](#jwtpayload)
    + [JwtRequest](#jwtrequest)
    + [JwtToken](#jwttoken-1)
    + [Login](#login)
    + [Login](#login-1)
    + [JWT access and refresh token request](#jwt-access-and-refresh-token-request)
    + [JWT access token request with refresh token](#jwt-access-token-request-with-refresh-token)
- [Operational Data](#operational-data)
  * [REST](#rest)
  * [DeviceCommand](#devicecommand)
    + [Polls the server to get commands.](#polls-the-server-to-get-commands)
    + [Creates new device command.](#creates-new-device-command)
    + [Query commands.](#query-commands)
    + [Polls the server to get commands.](#polls-the-server-to-get-commands-1)
    + [Get command](#get-command)
    + [Updates an existing device command.](#updates-an-existing-device-command)
    + [Waits for a command to be processed.](#waits-for-a-command-to-be-processed)
  * [DeviceNotification](#devicenotification)
    + [Poll for notifications](#poll-for-notifications)
    + [Create notification](#create-notification)
    + [Get notifications](#get-notifications)
    + [Poll for notifications](#poll-for-notifications-1)
    + [Get notification](#get-notification)
  * [Websockets](#websockets)

## Metadata
DeviceHive Metadata is the information about users, networks of devices, and the specific devices within these networks. This data can be accessed and modified via the REST api.

### User

Represents a user with credentials and API access rights (client or administrator). Administrators automatically have all possible API access rights.

| Method | Authorization | Uri	|
|--------|---------------|------|
| list | ManageUser | GET /user |
| get | GetCurrentUser | GET /user/{id}|
| insert |ManageUser | POST /user |
| update | UpdateCurrentUser | PUT /user/{id} | 
| delete | ManageUser | DELETE /user/{id} | 
| getCurrent | GetCurrentUser | GET /user/current | 
| updateCurrentUser | UpdateCurrentUser | PUT /user/current |
| getNetwork |ManageUser |GET /user/{id}/network/{networkId}| 
| assignNetwork | ManageUser|PUT /user/{id}/network/{networkId}| 
| unassignNetwork | ManageUser|DELETE /user/{id}/network/{networkId}| 

#### Resource Representation
|Name|Description|Schema|
|---|---|---|
|**admin**  <br>*optional*|**Default** : `false`|boolean|
|**data**  <br>*optional*||JsonStringWrapper|
|**id**  <br>*optional*||integer (int64)|
|**lastLogin**  <br>*optional*||string (date-time)|
|**login**  <br>*required*|**Length** : `1 - 128`|string|
|**loginAttempts**  <br>*optional*||integer (int32)|
|**passwordHash**  <br>*optional*||string|
|**passwordSalt**  <br>*optional*||string|
|**role**  <br>*optional*||enum (ADMIN, CLIENT)|
|**status**  <br>*optional*||enum (ACTIVE, LOCKED_OUT, DISABLED, DELETED)|

<a name="insertuser"></a>
#### Create user
```
POST /user
```


##### Description
Creates new user.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|User body|User|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|If successful, this method returns a User resource in the response body.|User|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="list"></a>
#### List users
```
GET /user
```


##### Description
Gets list of users.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**login**  <br>*optional*|Filter by user login.|string||
|**Query**|**loginPattern**  <br>*optional*|Filter by user login pattern.|string||
|**Query**|**role**  <br>*optional*|Filter by user role. 0 is Administrator, 1 is Client.|integer (int32)||
|**Query**|**skip**  <br>*optional*|Number of records to skip from the result list.|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Result list sort field.|enum (ID, Login)||
|**Query**|**sortOrder**  <br>*optional*|Result list sort order. Available values are ASC and DESC.|enum (ASC, DESC)||
|**Query**|**status**  <br>*optional*|Filter by user status. 0 is Active, 1 is Locked Out, 2 is Disabled.|integer (int32)||
|**Query**|**take**  <br>*optional*|Number of records to take from the result list.|integer (int32)|`20`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns array of User resources in the response body.|< User > array|
|**400**|If request parameters invalid|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="getcurrent"></a>
#### Get current user
```
GET /user/current
```


##### Description
Get information about the current user.


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a User resource in the response body.|User|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**409**|If user is not signed in|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="updatecurrentuser"></a>
#### Update current user
```
PUT /user/current
```


##### Description
Updates an existing user. 
Only administrators are allowed to update any property of any user. User-level accounts can only change their own password in case:
1. They already have a password.
2. They provide a valid current password in the 'oldPassword' property.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|User body|User|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="getuser"></a>
#### Get user
```
GET /user/{id}
```


##### Description
Gets information about user and its assigned networks.
Only administrators are allowed to get information about any user. User-level accounts can only retrieve information about themselves.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a User resource in the response body.|User|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If user is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="updateuser"></a>
#### Update user
```
PUT /user/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|
|**Body**|**body**  <br>*required*|User body|User|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**404**|If user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="deleteuser"></a>
#### Delete user
```
DELETE /user/{id}
```


##### Description
Deletes an existing user.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If access key is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="getnetwork"></a>
#### Get user's network
```
GET /user/{id}/network/{networkId}
```


##### Description
Gets information about user/network association.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|
|**Path**|**networkId**  <br>*required*|Network identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a Network resource in the response body.|Network|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If user or network not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="assignnetwork"></a>
#### Assign network
```
PUT /user/{id}/network/{networkId}
```


##### Description
Associates network with the user.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|
|**Path**|**networkId**  <br>*required*|Network identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If user or network not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="unassignnetwork"></a>
#### Unassign network
```
DELETE /user/{id}/network/{networkId}
```


##### Description
Removes association between network and user.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|User identifier.|integer (int64)|
|**Path**|**networkId**  <br>*required*|Network identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If user or network not found.|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`



### Network

Represents an isolation entity that encapsulates multiple devices with controlled access.

| Method | Authorization                        | Uri                  |     
|--------|--------------------------------------|----------------------|
| list   | GetNetwork   | GET /network         | 
| get    |GetNetwork| GET /network/{id}    | 
| insert | ManageNetwork| POST /network        | 
| update | ManageNetwork | PUT /network/{id}    | 
| delete | ManageNetwork | DELETE /network/{id} | 

#### Resource Representation
|name | value |
|-----|-------|
| id | (integer, optional)|
| key | (string, optional) |
| name | (string) |
| description | (string, optional) |
| entityVersion | (integer, optional) |

<a name="insert"></a>
#### Create network
```
POST /network
```


##### Description
Creates new device network.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|Network body|Network|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|If successful, this method returns a Network resource in the response body.|Network|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


<a name="list"></a>
#### List networks
```
GET /network
```


##### Description
Gets list of device networks the client has access to.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**name**  <br>*optional*|Filter by network name.|string||
|**Query**|**namePattern**  <br>*optional*|Filter by network name pattern.|string||
|**Query**|**skip**  <br>*optional*|Number of records to skip from the result list.|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Result list sort field.|enum (ID, Name)||
|**Query**|**sortOrder**  <br>*optional*|Result list sort order.|enum (ASC, DESC)||
|**Query**|**take**  <br>*optional*|Number of records to take from the result list.|integer (int32)|`20`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns array of Network resources in the response body.|< Network > array|
|**400**|If request parameters invalid|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


<a name="get"></a>
#### Get network
```
GET /network/{id}
```


##### Description
Gets information about device network and its devices.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Network identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a Network resource in the response body.|Network|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If network not found|No Content|


##### Consumes

* `application/json`


<a name="update"></a>
#### Update network
```
PUT /network/{id}
```


##### Description
Updates an existing device network.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Network identifier.|integer (int64)|
|**Body**|**body**  <br>*required*|Network body|Network|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


<a name="delete"></a>
#### Delete network
```
DELETE /network/{id}
```


##### Description
Deletes an existing device network.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Network identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If network not found|No Content|


##### Consumes

* `application/json`


### Device

Represents a unit that runs microcode.

Method|Authorization|Uri
-----|-----|-----
list|GetDevice|GET /device
get|GetDevice|GET /device/{id}
register|RegisterDevice|PUT /device/{id}
delete|RegisterDevice|DELETE /device/{id}
equipment|GetDeviceState|GET /device/{id}/equipment
equipmentByCode| GetDeviceState| GET /device/{id}/equipment/{code}

#### Resource Representation

name | value 
-----|-------
id | (integer, optional)
guid | (string, optional)
name | (string)
data | (JsonStringWrapper, optional)
network | (NetworkVO, optional)
deviceClass | (DeviceClassVO, optional)
isBlocked | (boolean, optional)

<a name="list"></a>
#### List devices
```
GET /device
```


##### Description
Gets list of devices.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**deviceClassId**  <br>*optional*|Filter by associated device class identifier.|integer (int64)||
|**Query**|**deviceClassName**  <br>*optional*|Filter by associated device class name.|string||
|**Query**|**name**  <br>*optional*|Filter by device name.|string||
|**Query**|**namePattern**  <br>*optional*|Filter by device name pattern.|string||
|**Query**|**networkId**  <br>*optional*|Filter by associated network identifier.|integer (int64)||
|**Query**|**networkName**  <br>*optional*|Filter by associated network name.|string||
|**Query**|**skip**  <br>*optional*|Number of records to skip from the result list.|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Result list sort field.|enum (Name, Status, Network, DeviceClass)||
|**Query**|**sortOrder**  <br>*optional*|Result list sort order.|enum (ASC, DESC)||
|**Query**|**take**  <br>*optional*|Number of records to take from the result list.|integer (int32)|`20`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns array of Device resources in the response body.|< Device > array|
|**400**|If request parameters invalid|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="get"></a>
#### Get device
```
GET /device/{id}
```


##### Description
Gets information about device.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device unique identifier.|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a Device resource in the response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="register"></a>
#### Register device
```
PUT /device/{id}
```


##### Description
Registers or updates a device. For initial device registration, only 'name' and 'deviceClass' properties are required.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device unique identifier.|string|
|**Body**|**body**  <br>*required*|Device body|Device|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="delete"></a>
#### Delete device
```
DELETE /device/{id}
```


##### Description
Deletes an existing device.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device unique identifier.|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="equipment"></a>
#### Get device's equipment
```
GET /device/{id}/equipment
```


##### Description
Gets current state of device equipment.
The equipment state is tracked by framework and it could be updated by sending 'equipment' notification with the following parameters:
equipment: equipment code
parameters: current equipment state


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device unique identifier.|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns an array of DeviceEquipment resources in the response body.|< DeviceEquipment > array|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="equipmentbycode"></a>
#### Get current state of equipment
```
GET /device/{id}/equipment/{code}
```


##### Description
Gets current state of device equipment by code.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**code**  <br>*required*|Equipment code.|string|
|**Path**|**id**  <br>*required*|Device unique identifier.|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a DeviceEquipment resource in the response body.|DeviceEquipment|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device or equipment is not found.|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`



### Device Class

Represents an entity that holds all meta-information about particular type of devices.

Method|Authorization|Uri
-----|-----|-----
list|ManageDeviceClass|GET /device/class
get|GetDevice|GET /device/class/{id}
insert|ManageDeviceClass|POST /device/class
update|ManageDeviceClass|PUT /device/class/{id}
delete|ManageDeviceClass|DELETE /device/class/{id}

#### Resource Representation

name | value 
-----|-------
id | (integer, optional)
name | (string)
isPermanent | (boolean, optional)
data | (JsonStringWrapper, optional)
entityVersion | (integer, optional)
equipment | (Array[DeviceClassEquipmentVO], optional)

<a name="insertdeviceclass"></a>
#### Create device class
```
POST /device/class
```


##### Description
Creates new device class.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|Device class body|DeviceClass|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|If successful, this method returns a DeviceClass resource in the response body.|DeviceClass|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions or device class with same name exists.|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="getdeviceclasslist"></a>
#### List device classes
```
GET /device/class
```


##### Description
Gets list of device classes.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**name**  <br>*optional*|Filter by device class name.|string||
|**Query**|**namePattern**  <br>*optional*|Filter by device class name pattern.|string||
|**Query**|**skip**  <br>*optional*|Number of records to skip from the result list.|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Result list sort field.|enum (ID, Name)||
|**Query**|**sortOrder**  <br>*optional*|Result list sort order.|enum (ASC, DESC)||
|**Query**|**take**  <br>*optional*|Number of records to take from the result list.|integer (int32)|`20`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns array of DeviceClass resources in the response body.|< DeviceClass> array|
|**400**|If request parameters invalid|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="insertequipment"></a>
#### Create equipment
```
POST /device/class/{deviceClassId}/equipment
```


##### Description
Creates equipment


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceClassId**  <br>*required*|Device class {id}|integer (int64)|
|**Body**|**body**  <br>*required*|Equipment body|DeviceClassEquipment|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|Equipment successfully created|DeviceClassEquipment|
|**400**|Invalid request parameters|No Content|
|**403**|Duplicate equipment entry with code = {code} for device class with id :{id}|No Content|
|**404**|Device Class with current id Not Found|No Content|


##### Consumes

* `application/json`


<a name="getequipment"></a>
#### Get equipment
```
GET /device/class/{deviceClassId}/equipment/{id}
```


##### Description
Returns equipment by device class id and equipment id


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceClassId**  <br>*required*|Device class id|integer (int64)|
|**Path**|**id**  <br>*required*|Equipment id|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Equipment was found|DeviceClassEquipment|
|**404**|If equipment not found|No Content|


<a name="updateequipment"></a>
#### Update equipment
```
PUT /device/class/{deviceClassId}/equipment/{id}
```


##### Description
Updates equipment. Returns empty body if equipment updated.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceClassId**  <br>*required*|Device class id|integer (int64)|
|**Path**|**id**  <br>*required*|Equipment id|integer (int64)|
|**Body**|**body**  <br>*required*|Equipment body|[EquipmentUpdate](#equipmentupdate)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|Equipment successfully updated|No Content|
|**404**|If equipment not found|No Content|


##### Consumes

* `application/json`


<a name="deleteequipment"></a>
#### Delete equipment
```
DELETE /device/class/{deviceClassId}/equipment/{id}
```


##### Description
Deletes equipment


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceClassId**  <br>*required*|Device class id|integer (int64)|
|**Path**|**id**  <br>*required*|Equipment id|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|Equipment successfully deleted|No Content|
|**404**|If equipment not found|No Content|


##### Consumes

* `application/json`


<a name="getdeviceclass"></a>
#### Get device class
```
GET /device/class/{id}
```


##### Description
Gets information about device class and its equipment.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device class identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns a DeviceClass resource in the response body.|[DeviceClassWithEquipmentVO](#deviceclasswithequipmentvo)|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device class not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="updatedeviceclass"></a>
#### Update device class
```
PUT /device/class/{id}
```


##### Description
Updates an existing device class.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device class identifier.|integer (int64)|
|**Body**|**body**  <br>*required*|Device class body|DeviceClass|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**400**|If request is malformed|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If device class is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="deletedeviceclass"></a>
#### Update device class
```
DELETE /device/class/{id}
```


##### Description
Deletes an existing device class.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|Device class identifier.|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**204**|If successful, this method returns an empty response body.|No Content|
|**401**|If request is not authorized|No Content|
|**403**|If principal doesn't have permissions|No Content|
|**404**|If access key is not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`

### JwtToken

#### Resource Representation
<a name="jwtpayload"></a>
#### JwtPayload

|Name|Schema|
|---|---|
|**actions**  <br>*optional*|< string > array|
|**deviceGuids**  <br>*optional*|< string > array|
|**networkIds**  <br>*optional*|< string > array|
|**userId**  <br>*optional*|integer (int64)|


<a name="jwtrequest"></a>
#### JwtRequest

|Name|Schema|
|---|---|
|**login**  <br>*optional*|string|
|**password**  <br>*optional*|string|

<a name="jwttoken"></a>
#### JwtToken

|Name|Schema|
|---|---|
|**refreshToken**  <br>*optional*|string|

<a name="login"></a>
#### Login
```
POST /token
```


##### Description
Authenticates a user and returns a session-level JWT token.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|Access key request|JwtRequest|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns the object with the following properties in the response body.|JwtToken|
|**403**|If identity provider is not allowed|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="login"></a>
#### Login
```
GET /token
```


##### Description
Authenticates a user and returns a session-level JWT token.


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|If successful, this method returns the object with the following properties in the response body.|JwtToken|
|**403**|If identity provider is not allowed|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="tokenrequest"></a>
#### JWT access and refresh token request
```
POST /token/create
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**payload**  <br>*required*|Payload|JwtPayload|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|If successful, this method returns a JWT access and refresh token in the response body.|[JwtToken|
|**404**|If access token not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


<a name="refreshtokenrequest"></a>
#### JWT access token request with refresh token
```
POST /token/refresh
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**refreshToken**  <br>*required*|Refresh token|JwtToken|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|If successful, this method returns a JWT access token in the response body.|JwtToken|
|**404**|If access token not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `application/json`


## Operational Data

Operational data is created in real time and translated between devices and servers. It is required for the proper functioning of the IoT network. Operational data consists of Notifications and Commands. 

Notifications are units of information dispatched from devices.

Commands are sent to devices and typically mean some command that is to be executed by the device.

### REST

### DeviceCommand

<a name="pollmany"></a>
#### Polls the server to get commands.
```
GET /device/command/poll
```


##### Description
This method returns all device commands that were created after specified timestamp.
In the case when no commands were found, the method blocks until new command is received. If no commands are received within the waitTimeout period, the server returns an empty response. In this case, to continue polling, the client should repeat the call with the same timestamp value.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**deviceGuids**  <br>*optional*|List of device GUIDs|string||
|**Query**|**limit**  <br>*optional*|Limit number of commands|integer (int32)|`100`|
|**Query**|**names**  <br>*optional*|Command names|string||
|**Query**|**timestamp**  <br>*optional*|Timestamp to start from|string||
|**Query**|**waitTimeout**  <br>*optional*|Wait timeout in seconds|integer (int64)|`30`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|< DeviceCommand > array|


##### Consumes

* `application/json`


<a name="insert"></a>
#### Creates new device command.
```
POST /device/{deviceGuid}/command
```


##### Description
Creates new device command, stores and returns command with generated id.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string|
|**Body**|**body**  <br>*required*|Command body|DeviceCommand|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|DeviceCommand|
|**404**|If device not found|No Content|


##### Consumes

* `application/json`


<a name="query"></a>
#### Query commands.
```
GET /device/{deviceGuid}/command
```


##### Description
Gets list of commands that has been received in specified time range.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string||
|**Query**|**command**  <br>*optional*|Command name|string||
|**Query**|**end**  <br>*optional*|End timestamp|string||
|**Query**|**skip**  <br>*optional*|Skip param|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Sort field|string|`"timestamp"`|
|**Query**|**sortOrder**  <br>*optional*|Sort order|string||
|**Query**|**start**  <br>*optional*|Start timestamp|string||
|**Query**|**status**  <br>*optional*|Command status|string||
|**Query**|**take**  <br>*optional*|Limit param|integer (int32)|`100`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|< DeviceCommand > array|


##### Consumes

* `application/json`


<a name="poll"></a>
#### Polls the server to get commands.
```
GET /device/{deviceGuid}/command/poll
```


##### Description
This method returns all device commands that were created after specified timestamp.
In the case when no commands were found, the method blocks until new command is received. If no commands are received within the waitTimeout period, the server returns an empty response. In this case, to continue polling, the client should repeat the call with the same timestamp value.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string||
|**Query**|**limit**  <br>*optional*|Limit number of commands|integer (int32)|`100`|
|**Query**|**names**  <br>*optional*|Command names|string||
|**Query**|**timestamp**  <br>*optional*|Timestamp to start from|string||
|**Query**|**waitTimeout**  <br>*optional*|Wait timeout in seconds|integer (int64)|`30`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|< DeviceCommand > array|


##### Consumes

* `application/json`


<a name="get"></a>
#### Get command 
```
GET /device/{deviceGuid}/command/{commandId}
```


##### Description
Gets command by device GUID and command id


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**commandId**  <br>*required*|Command Id|string|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|DeviceCommand|
|**404**|If device or command not found|No Content|


##### Consumes

* `application/json`


<a name="update"></a>
#### Updates an existing device command.
```
PUT /device/{deviceGuid}/command/{commandId}
```


##### Description
Updates an existing device command.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**commandId**  <br>*required*|Command Id|integer (int64)|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string|
|**Body**|**body**  <br>*required*|Command body|DeviceCommand|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|DeviceCommand|
|**404**|If device or command not found|No Content|


##### Consumes

* `application/json`


<a name="wait"></a>
#### Waits for a command to be processed.
```
GET /device/{deviceGuid}/command/{commandId}/poll
```


##### Description
Waits for a command to be processed.<br><br>This method returns a command only if it has been processed by a device.<br><br>In the case when command is not processed, the method blocks until device acknowledges command execution. If the command is not processed within the waitTimeout period, the server returns an empty response. In this case, to continue polling, the client should repeat the call.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**commandId**  <br>*required*|Command Id|string||
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string||
|**Query**|**waitTimeout**  <br>*optional*|Wait timeout in seconds (default: 30 seconds, maximum: 60 seconds). Specify 0 to disable waiting.|integer (int64)|`30`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|DeviceCommand|
|**204**|Command was not processed during waitTimeout.|No Content|
|**400**|Command with commandId was not sent for device with deviceGuid or wrong input parameters.|No Content|
|**404**|Device or command was not found.|No Content|


##### Consumes

* `application/json`


<a name="devicenotification_resource"></a>
### DeviceNotification

<a name="pollmany"></a>
#### Poll for notifications 
```
GET /device/notification/poll
```


##### Description
Polls new device notifications.

This method returns all device notifications that were created after specified timestamp.

In the case when no notifications were found, the method blocks until new notification is received. If no notifications are received within the waitTimeout period, the server returns an empty response. In this case, to continue polling, the client should repeat the call with the same timestamp value.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Query**|**deviceGuids**  <br>*optional*|Device guids|string||
|**Query**|**names**  <br>*optional*|Notification names|string||
|**Query**|**timestamp**  <br>*optional*|Timestamp to start from|string||
|**Query**|**waitTimeout**  <br>*optional*|Wait timeout|integer (int64)|`30`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|< DeviceNotification > array|


<a name="insert"></a>
#### Create notification
```
POST /device/{deviceGuid}/notification
```


##### Description
Creates notification


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string|
|**Body**|**body**  <br>*required*|Notification body|DeviceNotification|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**201**|notification sent|DeviceNotification|
|**400**|If request is malformed|No Content|
|**403**|If device is not connected to network|No Content|
|**404**|If device not found|No Content|


##### Consumes

* `application/json`


<a name="query"></a>
#### Get notifications
```
GET /device/{deviceGuid}/notification
```


##### Description
Returns notifications by provided parameters


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string||
|**Query**|**end**  <br>*optional*|End timestamp|string||
|**Query**|**notification**  <br>*optional*|Notification name|string||
|**Query**|**skip**  <br>*optional*|Skip param|integer (int32)|`0`|
|**Query**|**sortField**  <br>*optional*|Sort field|string|`"timestamp"`|
|**Query**|**sortOrder**  <br>*optional*|Sort order|string||
|**Query**|**start**  <br>*optional*|Start timestamp|string||
|**Query**|**take**  <br>*optional*|Limit param|integer (int32)|`100`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|successful operation|DeviceNotification|


<a name="poll"></a>
#### Poll for notifications 
```
GET /device/{deviceGuid}/notification/poll
```


##### Description
Polls new device notifications for specified device Guid.

This method returns all device notifications that were created after specified timestamp.

In the case when no notifications were found, the method blocks until new notification is received. If no notifications are received within the waitTimeout period, the server returns an empty response. In this case, to continue polling, the client should repeat the call with the same timestamp value.


##### Parameters

|Type|Name|Description|Schema|Default|
|---|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string||
|**Query**|**names**  <br>*optional*|Notification names|string||
|**Query**|**timestamp**  <br>*optional*|Timestamp to start from|string||
|**Query**|**waitTimeout**  <br>*optional*|Wait timeout|integer (int64)|`30`|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|< DeviceNotification > array|


<a name="get"></a>
#### Get notification
```
GET /device/{deviceGuid}/notification/{id}
```


##### Description
Returns notification by device guid and notification id


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceGuid**  <br>*required*|Device GUID|string|
|**Path**|**id**  <br>*required*|Notification id|integer (int64)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Returned notification by device guid and notification id|DeviceNotification|
|**404**|If device or notification not found|No Content|

### Websockets

The service allows devices to exchange messages with the DeviceHive server using a single persistent connection.

After connection is established, devices need to register using the device/save message, perform authentication and then start sending notifications using the notification/insert message.

Devices may also subscribe to commands using the command/subscribe message and then start receiving server-originated messages about new commands.

Message|Originator|Authorization|Description
-----|-----|-----|-----
authenticate|Device|None|Authenticates a device. After successful authentication, all subsequent messages may exclude deviceId and deviceKey parameters.
command/subscribe|Device|Device|Subscribes the device to commands. After subscription is completed, the server will start to send command/insert messages to the connected device.
command/unsubscribe|Device|Device|Unsubscribes the device from commands.
command/update|Device|Device|Updates an existing device command.
device/get|Device|Device|Gets information about the current device.
device/save|Device|Device|Registers or updates a device.
notification/insert|Device|Device|Creates new device notification.
server/info|Device|None|Gets meta-information of the current API.
srv: command/insert|Server|n/a|Notifies the device about new command.