# Modules


|*Name*|*ModuleTypeID Hex*|*ModuleTypeID Decimal*|*Summary*|
--- | --- | --- | ---
|[[SwitchAdapter]]          |0x0000|0| Wraps an OpenFlow switch as a module.                                                      |
|[[SwitchRegistryModule]]   |0x0001|1| Provides detailed information about all switches in the network.                           |
|[[DeviceModule]]           |0x0002|2| Knows about all devices in the network (excluding switches).                               |
|[[LinkDiscoveryModule]]    |0x0005|5| Finds out about links between switches.                                                    |
|[[TopologyModule]]         |0x0006|6| Provides a full topology of the network, including switches and links between them.        |
|[[StatisticsModule]]       |0x0008|8| Collects port- and tablestatistics from Switches.                                          |

&nbsp;

# ZSDN Additional and Example Modules

## ZSDN C++ Modules

| Name | ModuleTypeID | Summary |
--- | --- | ---
| [[ARPModule]]              | 0x0003 HEX <br> 3 decimal | Answers ARP-Requests directly to reduce flooding in the network.                           |
| [[SimpleForwardingModule]] | 0x0004 HEX <br> 4 decimal | Packets are forwarded to their destinations using PacketOut messages. (Layer 2 forwarding) |
| [[ForwardingModule]]       | 0x0009 HEX <br> 9 decimal | Installs routes based on layer-2 info(dst-mac). |

## Other Modules

| Name | ModuleTypeID | Summary |
--- | --- | ---
| [[LoggingModule|https://github.com/zeroSDN/ZSDN-Controller/wiki/Administration-and-Logging#c-logging-module]] | 0x0010 HEX <br> 16 decimal | Logs all zmf pub/sub traffic |
| [[RestAdminModule|https://github.com/zeroSDN/ZSDN-Controller/wiki/Administration-and-Logging#java-rest-admin-module-restadmin]] | 0x0011 HEX <br> 17 decimal | REST Interface and Web UI|
| Reserved | 0x001* HEX <br> 16-31 decimal | Reserved for new ZSDN modules |

### Module dependencies:

![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/zsdn_dependencies_v6_modules.png)

&nbsp;

# Common Data Structures

|*Name*|*Summary*|
--- | --- 
|[[CommonTopology]]|Contains topology related data structures used by multiple topology discovery related modules.| 


# Brief Architectural Summary

All Modules share a common pattern for MessageTypes and protobuf message formats. This is explained in more detail here:  
[[Design_Document#Topics|MessageType and protobuf format]]

## MessageTypes

*These MessageTypes are reserved and all modules define their own MessageTypes as subtypes of these top-level types:* 
```protobuf
FROM.<MODULE>
TO.<MODULE>
REQUEST
REPLY
```

## Container

Protobuf messages relating to these top-level types *always use a top-level protobuf message*. for example, all Messages *FROM* a specific module are bundled up like this:


```protobuf
message From {
    oneof FromMsg {
        <FromMsg_1_Type> <fromMsg_1_Name> = 1;
        <FromMsg_2_Type> <fromMsg_2_Name> = 2;
        ...
        <FromMsg_n_Type> <fromMsg_n_Name> = n;
    }
}
```
The same is true for TO, REQUEST and REPLY. This pattern allows easy extensions which can be handled at runtime - modules can depend on parsing the respective top-level message first, then check the actual Message they are interested in.

**ALL COMMUNICATION BASED ON PROTOBUFFERS IS HANDLED THIS WAY. NEVER TRY TO DIRECTLY PARSE A SUBMESSAGE!**

NOTE: Currently the controller doesn't handle VLAN tagged packets.