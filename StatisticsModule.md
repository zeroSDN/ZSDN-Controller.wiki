# StatisticsModule


&nbsp;

## Information 

|*ModuleTypeID (hex)* |0x0008|
--- | ---
|*ModuleTypeID (decimal)* |8|
|*Distribution support* |single instance|
|*Dependencies* |-|


&nbsp;

## Description


The StatisticsModule polls table- and port-statistics from each switch in the network. After receiving those statistics, it extracts the important information and publishes that information to everyone that is intressted in it. 


&nbsp;

## Services Provided (REQUEST/REPLY)

This module doesn't provide direct services. 

&nbsp;

## Publishes Events (FROM)

### StatisticEvent

After receiving a complete set of statistics from a switch, an event of this type will be published.

| | |
--- | ---
| _From-MessageType_ | [[FROM.STATISTICS_MODULE.STATISTICS_EVENT.ADDED|StatisticsModule#MessageTypes]] |
| _From-Payload_ | [[From-Container|ZSDN-Core-Modules#container]] +<br>```message SwitchStats{```<br>```    required uint64 uniqueID = 1;```<br>```    optional PortStatslist portStats = 2;```<br>```    optional TableStatslist tableStats = 3;```<br>```}```<br><br><br>```message PortStatslist {```<br>```    repeated SinglePortStatistics portStats = 1;```<br>```}```<br><br><br>```message TableStatslist {```<br>```    repeated SingleTableStatistics tableStats = 1;```<br>```}```<br><br><br>```message SinglePortStatistics {```<br>```    required uint32 portNumber = 1; ```<br>```    optional uint64 numberOfPackagesReceived = 2;```<br>```    optional uint64 numberOfPackagesSent = 3;```<br>```    optional uint64 numberOfPackagesDropedByReceiver = 4;```<br>```    optional uint64 numberOfPackagesDropedBySender = 5;```<br>```    optional uint64 numberOfCollisions = 6;```<br>```    optional uint64 numberOfErrorsFromSender = 7;```<br>```    optional uint64 numberOfErrorsFromReceiver = 8;```<br>```    optional uint64 numberOfBytesReceived = 9;```<br>```    optional uint64 numberOfBytesSent = 10;```<br>```}```<br><br><br>```message SingleTableStatistics {```<br>```    required uint32 tableID = 1;```<br>```    optional uint32 activeEntries = 2;```<br>```    optional uint64 PackagesLookedUp = 3;```<br>```    optional uint64 PackagesHittingTheTable = 4;```<br>```    optional uint32 maxEntries = 5;```<br>```}``` |


&nbsp;

## MessageTypes

For a detailed list of all supported topics, see the [[StatisticsModule.topics|https://github.com/zeroSDN/ZSDN-Controller/blob/master/modules/cpp/StatisticsModule/StatisticsModule.topics]] file.


&nbsp;

## Implementation Details


**Enabling:**

On enabling this Module subscribes itself to SwitchAdapter multipart replies. From all possible multipart replies, only two the following messagetypes are interesting for this module:
* Table Stats Reply
* Port Stats Reply

The information contained in these packet_in messages is used for collecting data about the sending switch.

After subscribing successfully, a polling thread will be started.
This thread is sending requests for table- and portstatistics to all Switchadapters in the network. The time between each request is set to 5 seconds by default.

**Thread Behaviour:**

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/PollingThread.jpg)

**Packet_in handling:**

Upon receiving a packet_in the module checks the ZmfMessage for the messagetype.
If the received message is a *Table_stats_reply* message, the StatisticsModule gathers the following informations:

| Table Statistics | Description |
--- | ---
| active_count | Number of active entries. |
| lookup_count | Number of packets looked up in table. |
| matched_count | Number of packets that hit table. |
| table_id|Identifier of table.  Lower numbered tables
are consulted first. |
| max_entries | Max number of entries supported. (only available in open flow version 1.0) |

If the received message is a *Port_stats_reply* message, the StatisticsModule gathers the following information:

| Port Statistics | Description |
--- | ---
| port_no | Number of the port |
| rx_packets | Number of received packets. |
| tx_packets | Number of transmitted packets. |
| rx_bytes | Number of received bytes. |
| tx_bytes | Number of transmitted bytes. |
| rx_dropped | Number of packets dropped by RX. |
| tx_dropped | Number of packets dropped by TX. |
| rx_errors | Number of receive errors.  This is a super-set of more specific receive errors and should be greater than or equal to the sum of all rx_*_err values. |
| tx_errors | Number of transmit errors.  This is a super-set of more specific transmit errors and should be greater than or equal to the sum of all
tx_*_err values (none currently defined.) |
| collisions | Number of collisions. |

**Data Management:**

Table- and portstatistics received are stored in a map. After a switch sent both, table- and portstatistics, the statistics will be published and removed from the map.
The unique ID of a switch provides an easy way to add statistics to a map.


**Switch Detection:**

This Module uses the peerRegistry of Zmf to receive all active Switches. Before sending new statistic requests, the module checks if there were switches added to the network.
New Switches will get requests after a few seconds though.

### Subscriptions used (FROM)

---

**MessageType:** [[FROM.SWITCH_ADAPTER.OPENFLOW.OF_1_0_BARRIER_REPLY_OF_1_3_MULTIPART_REPLY|SwitchAdapter#OpenFlow-from-Switch]]  
**Comment:** Receiving multipart messages containing statistics from Switches using Openflow Version 1.3.  

---

**MessageType:** [[FROM.SWITCH_ADAPTER.OPENFLOW.OF_1_0_STATS_REPLY_OF_1_3_TABLE_MOD|SwitchAdapter#OpenFlow-from-Switch]]  
**Comment:** Receiving Stats_reply messages receiving statistics from Switches using Openflow Version 1.0.

---

&nbsp;


### Packet_In Behaviour

*Packet_In for Openflow Version 1.3 Request:*

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/PacketIn1.jpg)



&nbsp;


*Packet_In for Openflow Version 1.0 Request:*

![ZeroSDN SwitchRegistry main methods](http://alki.square7.de/zsdn/PacketIn2.jpg)