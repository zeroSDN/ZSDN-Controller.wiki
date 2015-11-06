# LinkDiscoveryModule

&nbsp;

## Information 

|*ModuleTypeID (hex)* |0x0005|
--- | ---
|*ModuleTypeID (decimal)* |5|
|*Distribution support* |single instance|
|*Dependencies* |[[SwitchRegistryModule]]|


&nbsp;

## Description

The LinkDiscoveryModule detects and knows all links between switches in the SDN-network and each links properties. These links are directed, meaning there will be two directed links for each bidirectional connection between switches. It also detects broken links.

&nbsp;

## Configuration

The configuration file for this module must define the following variable:

|*Config*|*Type*|*Description*|
--- | --- | ---
|ZSDN_LINK_DISCOVERY_MODULE_UPDATE_CYCLE|Integer| Frequency of link discovery messages sent to the network (milliseconds). A higher value increases link establish/failure detection rate but may impact performance.|


&nbsp;

## Services Provided (REQUEST/REPLY)


----

&nbsp;

### GetAllSwitchLinks

Queries all links between switches known to the LinkDiscoveryModule. The Reply contains 0 or more SwitchToSwitchLinks.

| | |
--- | ---
| _Request-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REQUEST.LINK_DISCOVERY_MODULE.GET_ALL_SWITCH_LINKS]] |
| _Request-Payload_ | [[ZSDN_Core-Modules#Container|Request-Container]] +<br>```
message GetAllSwitchLinksRequest {}``` |
| _Reply-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REPLY.LINK_DISCOVERY_MODULE.GET_ALL_SWITCH_LINKS]] |
| _Reply-Payload | [[ZSDN_Core-Modules#Container|Reply-Container]] +<br>``` 
message GetAllSwitchLinksReply {
    repeated  SwitchToSwitchLink switch_links = 1;
}``` |

----

&nbsp;

### GetLinksFromSwitch

Queries all SwitchToSwitchLinks _coming_ from the switch given in the request. In other words, this will return all *outgoing* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n links are returned.

| | |
--- | ---
| _Request-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_FROM_SWITCH]] |
| _Request-Payload_ | [[ZSDN_Core-Modules#Container|Request-Container]] +<br>```
message GetLinksFromSwitchRequest {
    required uint64 switch_dpid = 1;
}``` |
| _Reply-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_FROM_SWITCH]] |
| _Reply-Payload_ | [[ZSDN_Core-Modules#Container|Reply-Container]] +<br>```
message GetLinksFromSwitchReply {
    required bool switch_exists = 1;
    repeated SwitchToSwitchLink links_from_switch = 2;
}``` |

----

&nbsp;

### GetLinksToSwitch

Queries all SwitchToSwitchLinks _ending_ at the switch given in the request. In other words, this will return all *incoming* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n links are returned.

| _Request-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_TO_SWITCH]] |
| _Request-Payload_ | [[ZSDN_Core-Modules#Container|Request-Container]] +<br>```
message GetLinksToSwitchRequest {
    required uint64 switch_dpid = 1;
}``` |
| _Reply-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_TO_SWITCH]] |
| _Reply-Payload_ | [[ZSDN_Core-Modules#Container|Reply-Container]] +<br>```
message GetLinksToSwitchReply {
    required bool switch_exists = 1;
    repeated SwitchToSwitchLink links_to_switch = 2;
}``` |

----

&nbsp;

### GetAllLinksOfSwitch

Queries all SwitchToSwitchLinks _ending_ at *AND* _coming_ from the switch given in the Request. In other words, this will return all *incoming* AND *outgoing* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n incoming and 0 to n outgoing links are returned.

| _Request-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REQUEST.LINK_DISCOVERY_MODULE.GET_ALL_LINKS_OF_SWITCH]] |
| _Request-Payload_ | [[ZSDN_Core-Modules#Container|Request-Container]] +<br>```
message GetAllLinksOfSwitchRequest {
    required uint64 switch_dpid = 1;
}``` |
| _Reply-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REPLY.LINK_DISCOVERY_MODULE.GET_ALL_LINKS_OF_SWITCH]] |
| _Reply-Payload_ | [[ZSDN_Core-Modules#Container|Reply-Container]] +<br>```
message GetAllLinksOfSwitchReply {
    required bool switch_exists = 1;
    repeated SwitchToSwitchLink links_from_switch = 2;
    repeated SwitchToSwitchLink links_to_switch = 3;
}``` |

----

&nbsp;

### GetLinksBetweenTwoSwitches

Queries the LinkDiscoveryModule if there are links between two Switches (Switch_A -> Switch_B and/or Switch_B -> Switch_A). If one or both of the switches do not exist, _both_switches_exist_ will be set to *false*, and 0 links are returned. If both switches exist, 0 to n links from switch a to switch b as well as 0 to n links from switch b to switch a will be returned. Since switches could be connected witch each other by multiple links, the result may contain more than one link in each direction.

| _Request-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_BETWEEN_TWO_SWITCHES]] |
| _Request-Payload_ | [[ZSDN_Core-Modules#Container|Request-Container]] +<br>```
message GetLinksBetweenTwoSwitchesRequest {
    required uint64 switch_a_dpid = 1;
    required uint64 switch_b_dpid = 2;
}``` |
| _Reply-MessageType_ | [[LinkDiscoveryModule#MessageTypes|REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_BETWEEN_TWO_SWITCHES]] |
| _Reply-Payload_ | [[ZSDN_Core-Modules#Container|Reply-Container]] +<br>```
message GetLinksBetweenTwoSwitchesReply {
    required bool both_switches_exists = 1;
    repeated SwitchToSwitchLink links_from_switch_a_to_switch_b = 2;
    repeated SwitchToSwitchLink links_from_switch_b_to_switch_a = 3;
}``` |

----

&nbsp;

## Publishes Events (FROM)

### SwitchLinkEvent

When a switchLink is added or removed, an event of this type is published.

| _From-MessageType_ | [[LinkDiscoveryModule#MessageTypes|FROM.LINK_DISCOVERY_MODULE.SWITCH_LINK_EVENT.*(ADDED/REMOVED)]] |
| _From-Payload_ | [[ZSDN_Core-Modules#Container|From-Container]] +<br>```
message SwitchLinkEvent{
    oneof SwitchLinkEventType {
        SwitchToSwitchLink switch_link_added = 1;
        SwitchToSwitchLink switch_link_removed = 2;
    }
}``` |


&nbsp;

## MessageTypes


For a detailed list of all supported topics, see the [[LinkDiscoveryModule.topics|https://github.com/zeroSDN/ZSDN-Controller/blob/master/modules/cpp/LinkDiscoveryModule/LinkDiscoveryModule.topics]] file.


&nbsp;

## Implementation Details

Regularily (Once a second default, but configurable) send out custom-packets (Currently uses custom packets with the custom ethertype 0x511, LLDP implementation pending) to all switches, all ports. obtain all switches from SwitchRegistryModule, and subscribe for changesEvents of switches. 


The packet contains custom payload (prefer protobuffer over custom binary format. containing uinque ID, senderAttachmentPoint, timestamp (can optionally use to measure latency)
create LinkDiscoveryModuleInternal.proto, importing CommonTopology.proto,

this has a message, e.g.


```protobuf
message LinkDiscoveryMessage {
    required uint64 uniqueId = 1;
    required common.topology.AttachmentPoint senderAttachmentPoint = 2;
    required uint64 sendTimestamp = 3;
}
```


Switches will send it back to controller.
From the info of the payload and the PacketIn message, a link can be figured out. Sends Linkchangeevents accordingly if new results differ from old results. Doesn't immediatly assume a link to be down but declares it down after x unsuccessful tries. 
Further versions may also subscribe to openflow-port-status events sent by switches, which could be used to react very fast to a link down. For now, we wanted a stable, probably slow reacting but reliable solution. 


!LinkDiscoveryModule_Sequence.png!

### Subscriptions used (FROM)

**MessageType:** [[SwitchAdapter#OpenFlow-from-Switch|FROM.SWITCH_ADAPTER.OPENFLOW.PACKET_IN.CUSTOM\(0x511F\)]]
**Comment:** Receiving 0x511F-packets send by this module to the switches.
**MessageType:** [[SwitchRegistryModule#SwitchEvent|FROM.SWITCH_REGISTRY_MODULE.SWITCH_EVENT.*(ADDED/REMOVED/CHANGED)]]
**Comment:** Update local Switch cache.

&nbsp;

### Publishes (TO)

**MessageType:** [[SwitchAdapter#OpenFlow-to-Switch|TO.SWITCH_ADAPTER.SWITCH_INSTANCE(switchID).OPENFLOW.PACKET_OUT]]
**Comment:** Flooding LLDP-packets into the network to discover links between switches.

&nbsp;