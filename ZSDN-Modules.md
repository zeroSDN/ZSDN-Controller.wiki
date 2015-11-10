# Core-Modules

|*Name*|*ModuleTypeID*|*Summary*|
--- | --- | --- | ---
|[[SwitchAdapter]]          |0x0000| Wraps an OpenFlow switch as a module.                                                      |
|[[SwitchRegistryModule]]   |0x0001| Provides detailed information about all switches in the network.                           |
|[[DeviceModule]]           |0x0002| Knows about all devices in the network (excluding switches).                               |
|[[LinkDiscoveryModule]]    |0x0005| Finds out about links between switches.                                                    |
|[[TopologyModule]]         |0x0006| Provides a full topology of the network, including switches and links between them.        |
|[[StatisticsModule]]       |0x0008| Collects port- and tablestatistics from Switches.                                          |

# Other Modules

| Name | ModuleTypeID | Summary |
--- | --- | --- | ---
| [[ARPModule]]              | 0x0003 | Answers ARP-Requests directly to reduce flooding in the network.                           |
| [[SimpleForwardingModule]] | 0x0004 | Packets are forwarded to their destinations using PacketOut messages. (Layer 2 forwarding) |
| [[ForwardingModule]]       | 0x0009 | Installs routes based on layer-2 info(dst-mac). |
| [[LoggingModule|https://github.com/zeroSDN/ZSDN-Controller/wiki/Administration-and-Logging#c-logging-module]] | 0x0010 | Logs all zmf pub/sub traffic |
| [[RestAdminModule|https://github.com/zeroSDN/ZSDN-Controller/wiki/Administration-and-Logging#java-rest-admin-module-restadmin]] | 0x0011 | REST Interface and Web UI|
| Reserved | 0x001* | Reserved for new ZSDN modules |
### Module dependencies:

![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/zsdn_dependencies_v6_modules.png)

&nbsp;

# Common Data Structures

|*Name*|*Summary*|
--- | --- 
|[[CommonTopology]]|Contains topology related data structures used by multiple topology discovery related modules.| 

