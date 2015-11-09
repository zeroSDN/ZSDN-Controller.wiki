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