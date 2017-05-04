The DeviceHive Server is the central part of the framework which allows different components to interact with each other. The API provides access to information about registered components in the system, and allows them to exchange messages in real time.

## Metadata
DeviceHive Metadata is the information about users, networks of devices, and the specific devices within these networks. This data can be accessed and modified via the REST api.

### User

Represents a user with credentials and API access rights (client or administrator).

| Method | Authorization | Uri	| Description |
|--------|---------------|------|-------------|
| list | Administrator or Key (ManageUser) | GET /user | Gets list of users. |
| get | User or Key (GetCurrentUser) | GET /user/{id}| Gets information about user and its assigned networks. Only administrators are allowed to get information about any user. User-level accounts can only retrieve information about themselves. |
| insert | Administrator or Key (ManageUser) | POST /user | Creates new user. |
| update | User or Key (UpdateCurrentUser) | PUT /user/{id} | Updates an existing user. Only administrators are allowed to update any property of any user. User-level accounts can only change their own password. They provide a valid current password in the 'oldPassword' property. |
| delete | Administrator or Key (ManageUser) | DELETE /user/{id} | Deletes an existing user. |
| getCurrent | Administrator or Key (GetCurrentUser) | GET /user/current | Get information about the current user. |
| updateCurrentUser | Administrator or Key (UpdateCurrentUser) | PUT /user/current | Updates an existing user. Only administrators are allowed to update any property of any user. User-level accounts can only change their own password| 
| getNetwork | Administrator or Key (ManageUser) |GET /user/{id}/network/{networkId}| Gets information about user/network association. |
| assignNetwork | Administrator or Key (ManageUser) |PUT /user/{id}/network/{networkId}| Associates network with the user. |
| unassignNetwork | Administrator or Key (ManageUser) |DELETE /user/{id}/network/{networkId}| Removes association between network and user. |

#### Resource Representation
|name | value |
|-----|-------|
| id | (integer, optional) |
| login | (string) |
| passwordHash | (string, optional) |
| passwordSalt | (string, optional) |
| loginAttempts | (integer, optional) |
| role | (string, optional) = ['ADMIN', 'CLIENT'] |
| status | (string, optional) = ['ACTIVE', 'LOCKED_OUT', 'DISABLED', 'DELETED'] |
| lastLogin | (string, optional) |
| googleLogin | (string, optional) |
| facebookLogin | (string, optional) |
| githubLogin | (string, optional) |
| data | (JsonStringWrapper, optional) |
| admin | (boolean, optional) |


### Network

Represents an isolation entity that encapsulates multiple devices with controlled access.

| Method | Authorization                        | Uri                  | Description                  |       
|--------|--------------------------------------|----------------------|---------------------------------------|
| list   | Administrator or Key (GetNetwork)    | GET /network         | Gets list of device networks. The result list is limited to networks the client has access to. |
| get    | Administrator or Key (GetNetwork)    | GET /network/{id}    | Gets information about device network and its devices.                                         |
| insert | Administrator or Key (ManageNetwork) | POST /network        | Creates new device network.                                                                    |
| update | Administrator or Key (ManageNetwork) | PUT /network/{id}    | Updates an existing device network.                                                            |
| delete | Administrator or Key (ManageNetwork) | DELETE /network/{id} | Deletes an existing device network.                                                            |

#### Resource Representation
|name | value |
|-----|-------|
| id | (integer, optional)|
| key | (string, optional) |
| name | (string) |
| description | (string, optional) |
| entityVersion | (integer, optional) |

### Device

Represents a unit that runs microcode.

Method|Authorization|Uri|Description
-----|-----|-----|-----
list|User or Key (GetDevice)|GET /device|Gets list of devices.
get|User or Device or Key (GetDevice)|GET /device/{id}|Gets information about device.
register|User or Device or Key (RegisterDevice)|PUT /device/{id}|Registers or updates a device. For initial device registration, only 'name' and 'deviceClass' properties are required.
delete|User or Device or Key (RegisterDevice)|DELETE /device/{id}|Deletes an existing device.
equipment|User or Key (GetDeviceState)|GET /device/{id}/equipment|Gets current state of device equipment.

#### Resource Representation

name | value 
-----|-------
id | (integer, optional)
guid | (string, optional)
name | (string, optional)
data | (JsonStringWrapper, optional)
network | (NetworkVO, optional)
deviceClass | (DeviceClassVO, optional)
isBlocked | (boolean, optional)

### Device Class

Represents an entity that holds all meta-information about particular type of devices.

## Operational Data