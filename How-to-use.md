The DeviceHive Server is the central part of the framework which allows different components to interact with each other. The API provides access to information about registered components in the system, and allows them to exchange messages in real time.
## Contents
1. [Metadata](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#metadata)
    1. [User](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#user)
    2. [Network](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#network)
    3. [Device](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#device)
    4. [Device Class](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#device-class)
2. [Operational Data](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#operational-data)
    1. [REST](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#rest)
    2. [Websockets](https://github.com/devicehive/devicehive-java-server/wiki/How-to-use#websockets)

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
| getCurrent | GetCurrentUser)| GET /user/current | 
| updateCurrentUser | UpdateCurrentUser | PUT /user/current |
| getNetwork |ManageUser |GET /user/{id}/network/{networkId}| 
| assignNetwork | ManageUser|PUT /user/{id}/network/{networkId}| 
| unassignNetwork | ManageUser|DELETE /user/{id}/network/{networkId}| 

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
name | (string, optional)
data | (JsonStringWrapper, optional)
network | (NetworkVO, optional)
deviceClass | (DeviceClassVO, optional)
isBlocked | (boolean, optional)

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

## Operational Data

Operational data is created in real time and translated between devices and servers. It is required for the proper functioning of the IoT network. Operational data consists of Notifications and Commands. 

Notifications are units of information dispatched from devices.

Commands are sent to devices and typically mean some command that is to be executed by the device.

### REST

#### Device Notification
Method|Authorization|Uri|Description
-----|-----|-----|-----
query|GetDeviceNotification|GET /device/{deviceGuid}/notification|Returns notifications by provided parameters.
get|GetDeviceNotification|GET /device/{deviceGuid}/notification/{id}|Returns notification by device guid and notification id
insert|CreateDeviceNotification|POST /device/{deviceGuid}/notification|Creates new device notification.
poll|GetDeviceNotification|GET /device/{deviceGuid}/notification/poll|Polls new notifications for specific device. This method returns all device notifications that were created after specified timestamp.
pollMany|GetDeviceNotification|GET /device/notification/poll|Polls new device notifications. This method returns all device notifications that were created after specified timestamp.

#### Device Command
Method|Authorization|Uri|Description
-----|-----|-----|-----
query|GetDeviceCommand|GET /device/{deviceGuid}/command|Queries device commands.
get|GetDeviceCommand|GET /device/{deviceGuid}/command/{id}|Gets information about device command.
insert|CreateDeviceCommand|POST /device/{deviceGuid}/command|Creates new device command.
update|UpdateDeviceCommand|PUT /device/{deviceGuid}/command/{id}|Updates an existing device command.
poll|GetDeviceCommand|GET /device/{deviceGuid}/command/poll|Returns all device commands that were created after specified timestamp for specific device.
wait|GetDeviceCommand|GET /device/{deviceGuid}/command/{id}/poll| Wait for a command to be processed
pollMany|GetDeviceCommand|GET /device/command/poll|Polls new device commands.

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