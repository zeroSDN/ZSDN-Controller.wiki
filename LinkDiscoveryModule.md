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

---

**Config variable:** ZSDN_LINK_DISCOVERY_MODULE_UPDATE_CYCLE  
**Type:** Integer  
**Description:** Frequency of link discovery messages sent to the network (milliseconds). A higher value increases link establish/failure detection rate but may impact performance.

---

&nbsp;

## Services Provided (REQUEST/REPLY)


----

&nbsp;

### GetAllSwitchLinks

Queries all links between switches known to the LinkDiscoveryModule. The Reply contains 0 or more SwitchToSwitchLinks.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.LINK_DISCOVERY_MODULE.GET_ALL_SWITCH_LINKS|LinkDiscoveryModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetAllSwitchLinksRequest {}``` |
| _Reply-MessageType_ | [[REPLY.LINK_DISCOVERY_MODULE.GET_ALL_SWITCH_LINKS|LinkDiscoveryModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetAllSwitchLinksReply {```<br>```    repeated  SwitchToSwitchLink switch_links = 1;```<br>```}``` |

----

&nbsp;

### GetLinksFromSwitch

Queries all SwitchToSwitchLinks _coming_ from the switch given in the request. In other words, this will return all *outgoing* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n links are returned.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_FROM_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksFromSwitchRequest {```<br>```    required uint64 switch_dpid = 1;```<br>```}``` |
| _Reply-MessageType_ | [[REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_FROM_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksFromSwitchReply {```<br>```    required bool switch_exists = 1;```<br>```    repeated SwitchToSwitchLink links_from_switch = 2;```<br>```}``` |

----

&nbsp;

### GetLinksToSwitch

Queries all SwitchToSwitchLinks _ending_ at the switch given in the request. In other words, this will return all *incoming* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n links are returned.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_TO_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksToSwitchRequest {```<br>```    required uint64 switch_dpid = 1;```<br>```}``` |
| _Reply-MessageType_ | [[REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_TO_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksToSwitchReply {```<br>```    required bool switch_exists = 1;```<br>```    repeated SwitchToSwitchLink links_to_switch = 2;```<br>```}``` |

----

&nbsp;

### GetAllLinksOfSwitch

Queries all SwitchToSwitchLinks _ending_ at *AND* _coming_ from the switch given in the Request. In other words, this will return all *incoming* AND *outgoing* links of the given switch. If no switch with the given switch_dpid exists, the reply will have the _switchExists_ field set to *false*, and 0 links are returned. If a switch with the given switch_dpid exists, _switchExists_ will be set to *true*, and 0 to n incoming and 0 to n outgoing links are returned.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.LINK_DISCOVERY_MODULE.GET_ALL_LINKS_OF_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetAllLinksOfSwitchRequest {```<br>```    required uint64 switch_dpid = 1;```<br>```}``` |
| _Reply-MessageType_ | [[REPLY.LINK_DISCOVERY_MODULE.GET_ALL_LINKS_OF_SWITCH|LinkDiscoveryModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetAllLinksOfSwitchReply {```<br>```    required bool switch_exists = 1;```<br>```    repeated SwitchToSwitchLink links_from_switch = 2;```<br>```    repeated SwitchToSwitchLink links_to_switch = 3;```<br>```}``` |

----

&nbsp;

### GetLinksBetweenTwoSwitches

Queries the LinkDiscoveryModule if there are links between two Switches (Switch_A -> Switch_B and/or Switch_B -> Switch_A). If one or both of the switches do not exist, _both_switches_exist_ will be set to *false*, and 0 links are returned. If both switches exist, 0 to n links from switch a to switch b as well as 0 to n links from switch b to switch a will be returned. Since switches could be connected witch each other by multiple links, the result may contain more than one link in each direction.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.LINK_DISCOVERY_MODULE.GET_LINKS_BETWEEN_TWO_SWITCHES|LinkDiscoveryModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksBetweenTwoSwitchesRequest {```<br>```    required uint64 switch_a_dpid = 1;```<br>```    required uint64 switch_b_dpid = 2;```<br>```}``` |
| _Reply-MessageType_ | [[REPLY.LINK_DISCOVERY_MODULE.GET_LINKS_BETWEEN_TWO_SWITCHES|LinkDiscoveryModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN_Core-Modules#Container]] +<br>``` message GetLinksBetweenTwoSwitchesReply {```<br>```    required bool both_switches_exists = 1;```<br>```    repeated SwitchToSwitchLink links_from_switch_a_to_switch_b = 2;```<br>```    repeated SwitchToSwitchLink links_from_switch_b_to_switch_a = 3;```<br>```}``` |

----

&nbsp;

## Publishes Events (FROM)

### SwitchLinkEvent

When a switchLink is added or removed, an event of this type is published.

| | |
--- | ---
| _From-MessageType_ | [[FROM.LINK_DISCOVERY_MODULE.SWITCH_LINK_EVENT.*(ADDED/REMOVED)|LinkDiscoveryModule#MessageTypes]] |
| _From-Payload_ | [[From-Container|ZSDN_Core-Modules#Container]] +<br>``` message SwitchLinkEvent{```<br>```    oneof SwitchLinkEventType {```<br>```        SwitchToSwitchLink switch_link_added = 1;```<br>```        SwitchToSwitchLink switch_link_removed = 2;```<br>```    }```<br>```}``` |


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


![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/LinkDiscoveryModule_Sequence.png)

### Subscriptions used (FROM)

---

**MessageType:** [[FROM.SWITCH_ADAPTER.OPENFLOW.PACKET_IN.CUSTOM\(0x511F\)|SwitchAdapter#OpenFlow-from-Switch]]  
**Comment:** Receiving 0x511F-packets send by this module to the switches.  

---

**MessageType:** [[FROM.SWITCH_REGISTRY_MODULE.SWITCH_EVENT.*(ADDED/REMOVED/CHANGED|SwitchRegistryModule#SwitchEvent)]]  
**Comment:** Update local Switch cache.

---

&nbsp;

### Publishes (TO)

---

**MessageType:** [[TO.SWITCH_ADAPTER.SWITCH_INSTANCE(switchID).OPENFLOW.PACKET_OUT|SwitchAdapter#OpenFlow-to-Switch]]  
**Comment:** Flooding LLDP-packets into the network to discover links between switches.  

---

&nbsp;