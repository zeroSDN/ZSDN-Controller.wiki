# DeviceModule

&nbsp;

## Information 

|*ModuleTypeID (hex)* |0x0002|
--- | ---
|*ModuleTypeID (decimal)* |2|
|*Distribution support* |single instance|
|*Dependencies* |[[LinkDiscoveryModule]]|


&nbsp;

## Description


The DeviceModule knows what devices are connected to the SDN-network. A device is any entity with a MAC-address. SDN-switches do *NOT* count as devices. Use [[SwitchAdapter]] or [[SwitchRegistryModule]] to get information about switches.


&nbsp;

## Configuration

The configuration file for this module must define the following variable:

|*Config*|*Type*|*Description*|
--- | --- | ---
| ZSDN_DEVICE_MODULE_PROTOCOLS_TO_USE | comma separated list | The devicemodule can use ARP, IPv4 and IPv6 packets to learn about devices in the network. If performance is required, enabling only ARP is recommended. possible config value=ARP,IPv4,IPv6 (casing does not matter) |

&nbsp;

## Services Provided (REQUEST/REPLY)


----

&nbsp;

### GetAllDevices

Query all Devices known to the DeviceModule. Reply can contain 0 or more devices.

| | |
--- | --- | ---
| _.Request-MessageType_ | [[REQUEST.DEVICE_MODULE.GET_ALL_DEVICES|DeviceModule#MessageTypes]] |
| _.Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +```message GetAllDevicesRequest {}``` |
| _.Reply-MessageType_ | [[REPLY.DEVICE_MODULE.GET_ALL_DEVICES|DeviceModule#MessageTypes]] |
| _.Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +```message GetAllDevicesReply {```<br>```    repeated  "```[[Device|CommonTopology#Device]]```": devices = 1; ```<br>```}``` |

----

&nbsp;

### GetDeviceByMACaddress

Query for a single device. Request must contain MAC address of target device. Reply contains the device with that MAC address, or nothing, if the DeviceModule does not know any device with that MAC address.

| | |
--- | ---
|_.Request-MessageType|[[REQUEST.DEVICE_MODULE.GET_DEVICE_BY_MAC_ADDRESS|DeviceModule#MessageTypes]]|
|_.Request-Payload|[[Request-Container|ZSDN_Core-Modules#Container]] +```message GetDeviceByMACaddressRequest ```<br>```{```<br>```    required uint64 mac_address_of_device = 1;```<br>```}```|
|_.Reply-MessageType|[[REPLY.DEVICE_MODULE.GET_DEVICE_BY_MAC_ADDRESS|DeviceModule#MessageTypes]]|
|_.Reply-Payload|[[Reply-Container|ZSDN_Core-Modules#Container]] +```message GetDeviceByMACaddressReply {```<br>```    optional  "```[[Device|CommonTopology#Device]]```": device = 1;```<br>```}```|

----

&nbsp;

### GetDevicesByFilter

Queries all devices matching the filters provided in the request. A device has to satisfy all provided filters in order to be present in the reply. The reply may contain 0 or more devices. 

| | |
--- | ---
| _.Request-MessageType_ | [[REQUEST.DEVICE_MODULE.GET_DEVICES_BY_FILTER | DeviceModule#MessageTypes]] |
| _.Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +```message GetDevicesByFilterRequest {```<br>```    optional uint64 MAC_address_filter = 1;```<br>```    optional uint32 IPv4_address_filter = 2;```<br>```    optional bytes IPv6_address_filter = 3; // 16 bytes```<br>```    optional uint64 max_millis_since_last_seen_filter = 4;```<br>```    optional uint64 switch_dpid_filter = 5;```<br>```    optional "```[[AttachmentPoint|CommonTopology#AttachmentPoint]]```": attachment_point_filter = 6;```<br>```}``` |
| _.Reply-MessageType_ | [[REPLY.DEVICE_MODULE.GET_DEVICES_BY_FILTER|DeviceModule#MessageTypes]]|
| _.Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +```message GetDevicesByFilterReply {```<br>```    repeated  "```[[Device|CommonTopology#Device]]```": device = 1;```<br>```}``` |

----

&nbsp;

## Publishes Events (FROM)

### DeviceEvent

When a device is added, removed, or changed one of its attributes, an event of this type is published.

| | |
--- | ---
|_.From-MessageType|[[FROM.DEVICE_MODULE.DEVICE_EVENT.*(ADDED/REMOVED/CHANGED)|DeviceModule#MessageTypes]]|
|_.From-Payload|[[From-Container|ZSDN_Core-Modules#Container]] +```message DeviceEvent{```<br>```    oneof DeviceEventType {```<br>```        "```[[Device|CommonTopology#Device]]```": device_added = 1;```<br>```        "```[[Device|CommonTopology#Device]]```": device_removed = 2;```<br>```        DeviceChanged device_changed = 3;```<br>```    }```<br>```    message DeviceChanged {```<br>```        "```[[Device|CommonTopology#Device]]```": device_before = 1;```<br>```        required "```[[Device|CommonTopology#Device]]```": device_now = 2;```<br>```    }```<br>```}```|


&nbsp;

## MessageTypes


```
FROM = 0x02
    DEVICE_MODULE = 0x0002
        DEVICE_EVENT = 0x00
            ADDED = 0x00
            REMOVED = 0x01
            CHANGED = 0x02
	
REQUEST = 0x03
    DEVICE_MODULE = 0x0002
        GET_ALL_DEVICES = 0x00
        GET_DEVICE_BY_MAC_ADDRESS = 0x01
        GET_DEVICES_BY_FILTER = 0x02

REPLY = 0x04
    DEVICE_MODULE = 0x0002
        GET_ALL_DEVICES = 0x00
        GET_DEVICE_BY_MAC_ADDRESS = 0x01
        GET_DEVICES_BY_FILTER = 0x02
```


&nbsp;

## Implementation Details


*Enabling:*

By enabling this Module it subscribes itself to the configured packet_in topics of the [[SwitchAdapter]].
Possible packet_ins are for example: 

* ARP packet_in
* IPv4 packet_in
* IPv6 packet_in

The information contained in these packet_ins is used for discovering Devices according to the sender information submitted. 

Additionally the DeviceModule requests all Links between Switches for detection whether an added Device possibly may be a Switch and is therefore invalid.

*Packet_in handling:*

* From the ZmfMessage retrieved the necessary information is extracted.
* Switch ID and Port is received always (no matter which packet_in type)
* For ARP packet_ins the sender IPv4 address and the sender MAC address is stored together with the information about the Switch.
* For IPv4 packet_ins the source IPv4 address and the source MAC address is stored together with the information about the Switch.
* For IPv6 packet_ins the source IPv6 address and the source MAC address is stored together with the information about the Switch.

All Devices registered by the above describes method are stored in a Map. This Map has the MAC address of a Device as key and the Device itself as value.

*Adding / Updating / Removing a Device:*

* If a Device (with its corresponding MAC address) is not already registered at the DeviceModule the device gets added. If a new Device was added the DeviceModule publishs a DEVICE_EVENT ADDED.
* If the Device is already known to the DeviceModule checks whether this Device needs an update. If values are updated the DeviceModule publishs a DEVICE_EVENT CHANGED.
* If an added Device is detected as a Switch by the DeviceModule this specific Device will be removed and the DeviceModule publishs a DEVICE_EVENT REMOVED.

*Switch Detection:*
* The DeviceModule validates its known Devices against the known Switches retreived by the [[LinkDiscoveryModule]].
* A Device therefore is not valid if it is detected as a Switch. This Device will then be removed.

*Request handling:*

* Incoming requests are handled internally to the specific request type. According to these types the correct replies are generated and returned.
* If the given request type was unknown a reply with ReplyType NO_REPLY is returned.

### Subscriptions used (FROM)


| | |
--- | ---
|*MessageType*|*Comment*|
|[[FROM.SWITCH_ADAPTER.OPENFLOW.PACKET_IN.ARP|SwitchAdapter#OpenFlow-from-Switch]]|Receiving ARP-packets to find out about IPv4 based devices.|
|[[FROM.SWITCH_ADAPTER.OPENFLOW.PACKET_IN.IPv4|SwitchAdapter#OpenFlow-from-Switch]]|Receiving IPv4-packets to find out about IPv4 based devices.|
|[[FROM.SWITCH_ADAPTER.OPENFLOW.PACKET_IN.IPv6|SwitchAdapter#OpenFlow-from-Switch]]|Receiving IPv6-packets to find out about IPv6 based devices.|

&nbsp;

### Behavior for PacketIn

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/DeviceModule_Overview.png)

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/DeviceModule_ARP.png)

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/DeviceModule_IP.png)
&nbsp;