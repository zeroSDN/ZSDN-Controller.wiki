# TopologyModule

&nbsp;

## Information 

|*ModuleTypeID (hex)* |0x0006|
--- | ---
|*ModuleTypeID (decimal)* |6|
|*Distribution support* |single instance|
|*Dependencies* |[[SwitchRegistryModule]]<br>[[LinkDiscoveryModule]]|


&nbsp;

## Description

The TopologyModule combines the data provided by the [[SwitchRegistryModule]] and the [[LinkDiscoveryModule]]. This yields a datastructure representing the [[Topology|CommonTopology#Topology]] of the whole network, including [[Switches|CommonTopology#Switch]] and links between switches. [[Devices|CommonTopology#Device]] are _*NOT*_ part of the [[Topology|CommonTopology#Topology]]. Devices can be acquired from the [[DeviceModule]]. This module will publish changes in the [[Topology|CommonTopology#Topology]], and other modules can also request the current topology any time.
The [[Topology|CommonTopology#Topology]] is guaranteed to be consistent.
This guarantee comprises:

* All *[[Switches|CommonTopology#Switch]]* currently known to the TopologyModule are included in the [[Topology|CommonTopology#Topology]]. The [[SwitchRegistryModule]] dicates what [[Switches|CommonTopology#Switch]] are currently in the network. Since the TopologyModule cannot account for [[SwitchEvents|SwitchRegistryModule#SwitchEvent]] from the [[SwitchRegistryModule]] which it did not yet receive, the known [[Switches|CommonTopology#Switch]] of the TopologyModule are only eventually consistent with the ones known by the [[SwitchRegistryModule]]. 

* All *[[SwitchToSwitchLinks|CommonTopology#SwitchToSwitchLink]]* currently known to the TopologyModule are included in the [[Topology|CommonTopology#Topology]], _*given that both their [[AttachmentPoints|CommonTopology#AttachmentPoint]] map to [[Switches|CommonTopology#Switch]] (and a valid [[SwitchPort|CommonTopology#SwitchPort]] in them) included in this [[Topology|CommonTopology#Topology]]*_. The [[LinkDiscoveryModule]] dicates what SwitchToSwitchLinks are currently in the network. Since the TopologyModule cannot account for [[SwitchLinkEvents|LinkDiscoveryModule#SwitchLinkEvent]] from the [[LinkDiscoveryModule]] which it did not yet receive, the known [[SwitchToSwitchLinks|CommonTopology#SwitchToSwitchLink]] of the TopologyModule are only eventually consistent with the ones known by the [[LinkDiscoveryModule]].

This results in a [[Topology|CommonTopology#Topology]] which contains _*at most*_ as much information as provided by  the [[SwitchRegistryModule]] and the [[LinkDiscoveryModule]]. The exclusion of information guarantees that for each [[SwitchToSwitchLink|CommonTopology#SwitchToSwitchLink]], both endpoints ([[Switch|CommonTopology#Switch]]) exist in [[Topology|CommonTopology#Topology]].

&nbsp;

## Services Provided (REQUEST/REPLY)

----

&nbsp;

### GetTopology

Queries the latest consistent topology from the TopologyModule.

| | |
--- | ---
| _Request-MessageType_ | [[REQUEST.TOPOLOGY_MODULE.GET_TOPOLOGY|TopologyModule#MessageTypes]] |
| _Request-Payload_ | [[Request-Container|ZSDN-Core-Modules#container]] +<br>``` message GetTopologyRequest {}```|
| _Reply-MessageType_ | [[REPLY.TOPOLOGY_MODULE.GET_TOPOLOGY|TopologyModule#MessageTypes]] |
| _Reply-Payload_ | [[Reply-Container|ZSDN-Core-Modules#container]] +<br>``` message GetTopologyReply {```<br>```    required Topology topology = 1;```<br>```}``` |

----

&nbsp;

## Publishes Events (FROM)

### TopologyChangedEvent

This event is published when an updated consistent topology is available, which is different from the last published topology. 
 
| | |
--- | ---
| _From-MessageType_ | [[FROM.TOPOLOGY_MODULE.TOPOLOGY_CHANGED_EVENT|TopologyModule#MessageTypes]] |
| _From-Payload_ | [[From-Container|ZSDN-Core-Modules#container]] +<br>``` message TopologyChangedEvent{```<br>```   required Topology topology = 1;```<br>```}``` |


&nbsp;

## MessageTypes



For a detailed list of all supported topics, see the [[TopologyModule.topics|https://github.com/zeroSDN/ZSDN-Controller/blob/master/modules/cpp/TopologyModule/TopologyModule.topics]] file.

&nbsp;

## Implementation Details

**Enabling:**

On enabling this module subscribes itself to topics of the [[SwitchRegistryModule]] for SwitchEvents and to topics of the [[LinkDiscoveryModule]] for SwitchLinkEvents.

The information contained is used for building a Topology.

Additionally the TopologyModule initially requests all Switches from the [[SwitchRegistryModule]] and all Links between Switche from the [[LinkDiscoveryModule]].

**Building a stable Topology:**

The TopologyModule ensures that it will only publish a stable (hence valid) Topology. Stable in this context means that the delivered Topology only contains Links between Switches that are already known by the TopologyModule. Therefore it is not possible that the returned Topology will contain any Links that lead to no Switch.

**Request handling:**

* Incoming requests are handled internally to the specific request type. According to these types the correct replies are generated and returned.
* If the given request type was unknown a reply with ReplyType NO_REPLY is returned.

### Subscriptions used (FROM)

---

**MessageType:** [[FROM.LINK_DISCOVERY_MODULE.SWITCH_LINK_EVENT.*|LinkDiscoveryModule#SwitchLinkEvent]]  
**Comment:** Update topology based on link events.  

---

**MessageType:** [[FROM.SWITCH_REGISTRY_MODULE.SWITCH_EVENT.*|SwitchRegistryModule#SwitchEvent]]  
**Comment:** Update topology based on switch events.  

---

&nbsp;