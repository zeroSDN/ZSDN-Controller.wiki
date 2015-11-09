__**Welcome to the ZeroSDN wiki!**__

# What is ZSDN?

Zero Software Defined Networking (ZSDN) is a component based SDN controller. The software is fully distributed which means there are no central instances that control the whole network.
Instead it consists of multiple modules that are connected by a ZMQ (see http://zeromq.org) message BUS. The communication between modules is handled with google protobuffers. The excecution of each module is controlled by an instance of the *Zero Module Framework*.
Currently there exist two versions of this framework: The __ZMF__ which was written in C++ and the __JMF__ which was written in Java.
Both of them support the OpenFlow versions 1.0 und 1.3.

ZSDN is published under the Apache License Version 2.0.

# Overview

The *ZSDN ModuleFramework* controls the execution of a ZSDN module and connects it to the ZSDN system via ZMQ.
The ZMF is used by controller modules and switch adapter modules. 

The following ZSDN modules are currently available:

|*Name*|*Summary*|*Dependencies on modules*|
--- | --- | ---
|SwitchAdapter          | Wraps an OpenFlow switch as a module.                                                | - |
|SwitchRegistryModule  | Provides detailed information about all switches in the network                            | - |
|DeviceModule           | Knows about all devices in the network (excluding switches).                               | - |
|ARPModule             | Answers ARP-Requests directly to reduce flooding in the network.                           | DeviceModule |
|SimpleForwardingModule | Packets are forwarded to their destinations using PacketOut messages. (Layer 2 forwarding) | DeviceModule |
|LinkDiscoveryModule    | Finds out about links between switches.                                                    | SwitchRegistryModule |
|TopologyModule       | Provides a full topology of the network, including switches and links between them.        | SwitchRegistryModule, LinkDiscoveryModule |
|SwitchAdapterServer    | A module which listens on the openFlow port in order to start SwitchAdapter modules from incoming switch connections. | - |
|StatisticsModule       | Collects port- and tablestatistics from Switches                                                                      | - |
|ForwardingModule       | Installs routes based on layer-2 info(dst-mac).                                            | TopologyModule, DeviceModule |
|FlowRegistryModule     | Knows what flows are currently installed on all switches.                                 | |
|LoggingModule| Logs all zmf pub/sub traffic.                                     | - |
|RestAdminModule| provides REST-interface for enabling and disabling modules in the network| - |


As a developer, you may also be interested in the implementation details of these [[ZSDN Core-Modules]].

# Installation

## Prerequisites

* Install cmake
 * sudo apt-get install software-properties-common
 * sudo add-apt-repository ppa:george-edison55/cmake-3.x
 * sudo apt-get update
 * sudo apt-get install cmake build-essential

* Install Java 8
 * sudo add-apt-repository ppa:webupd8team/java
 * sudo apt-get update
 * sudo apt-get install oracle-java8-installer

* Install Maven
 * sudo apt-get install maven

* Install Mininet
 * sudo apt-get install mininet

* Install Git
 * sudo apt-get install git

* Clone Git Repository
 * git clone <url>


## Setup

Once you have downloaded or cloned the ZSDN repository to your local machine, switch to its root directory and run the _init-zsdn.sh_ script.
You can do this by opening an console in this folder and type the following:

<pre>./init-zsdn.sh </pre>

This starts the installation process of ZSDN which may take some time. You will need to confirm several steps and to enter your sudo-password in the second half of the process. When the installation was successfull you may run also the _build-all.sh_ script at any time, which rebuilds the executables of the most important project and stores them to the _/build_ directory. They can be used afterwards either by starting them manually via console oder by using our quick start tool.

## Cross Compilation

See __[[Crosscompiling_for_ARMRaspberry_Pi|Cross Compiling for ARM RaspberryPi]]__

# Quick Start

We provide a start-up tool with which you can easily start and stop instances of ZSDN modules. You can find the executable under "util/startup-selector/target".
Once the program is started you should see the UI with the following functions:


![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/start1.png)

*1. _Load Modules_*  
Here you can specify a path to a folder from which then all executables of ZSDN Modules are loaded into the application recursively (lists also modules in subdirectories).

*2. _Add_*  
If you click the button 'add' you also have the possibility to add another module to the list manually. You need to add the additional information, e.g. path to the module, on your own. For details see also how to edit an existing module.


![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/start2.png)

*3. _Edit_*  
In the picture above you can see the windows that appears if you want to edit existing module. It looks the same if you want to add a new one. As you can see you can add/change here the following configurations:
* _Module Name_: The name the module should carry, for example 'SwitchAdapter'.
* _Description_: Here you may add a description of this module that is displayed in the tool afterwards.
* _Path_: The path to the folder containing the compiled executable of the module. If you add modules via 'Load Modules', this is filled in automatically.
* _Config File_: Every modules needs a config text file which contains the specified configuration the module should be started with. You can find a default config file under /examples/example-configs/zmf_module.config.
* _Additional Parameters_: Your module may need to be started with some additional parameters. You can add theme here, each seperated by ' '(space). If you wish no additional parameters, you can leave this field empty.

*4. _Remove_*  
Here you can remove an existing module from the list.

*5. _Start All_*  
Press this button to start all modules that are currently in the list. 
If starting was successful, they will change their state from 'Stopped' to 'Running'.

*6. _Stop All_*  
This shuts down every module that is currently running. Their state should then change from 'Running' to 'Stopped'.

*7. _Start_*  
This starts the specific module that you have selected from the list on the left side. Once it is running, you can see it's console- and logging output in the area above.

*8. _Stop_*  
This shuts down the selected module. You should see a message in the output area that the module has been stopped after you pressed this button.

*_Saving the list_*  
Additionally you can save the current module list over the _File_ menu on top. It will be saved as an xml file which can be loaded again the next time you start the application.

*_How to create a module list:_*
* Click on "Load Modules" and select a directory containing the modules.
* Then select the modules in the module list on the left side.
* Click on "edit"
 * You need to select a config file in order to run a module. 
We provide a example config file under "/examples/example-configs/zmf_module.config"
 * If needed, also add parameters seperated by a blank (e.g. for SwitchAdapter "1.3 6633" for OpenFlow version and port)
* If you selected a config file and possible parameters, you now can start the module
* You can also save the created module list by clicking on "File" at the menu bar. 
You then can save it as a .xml file

# Working With ZSDN

## Structure Of The Framework



![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/ZMF.png)

As the figure shows, the framework consists of several units: the _ZMFCore_, which encapsulates the main functionality of the framework such as starting and stopping of modules. Also it provides an interface that modules can use for accessing the framework and for connecting to other modules through it. These modules are always derived from the _AbstractModule_-class.

Furthermore, the ZMFCore controls the execution of two more essential services that are started and stopped with an instance of the ZMF. The first is called the _PeerDiscoveryService_ which subscribes to a multicast group in the network to which all other ZMF instances also subscribe. The service frequently sends out so called heartbeats in form of udp-multicast messages. This way every instance of the ZMF knows about all other module instances that are available at this time and what state the currently have.

The _ZMQMessagingService_ provides functionality to modules that can be used for sending direct ZMQ request messages to other modules and for receiving their replies in the same way. It can also be used to publish ZMQ messages to a certain topic or to receive messages from other modules through a preceding subscription to this topic.

Module applications call the run method of the ZMF framework (eg. from the main method) to start the ZMF instance.

For further information about ZMF see [[ZMF_Design|ZMF Design]].

## Module Implementations

Currently there exist module implementations for the following [[ZSDN Core-Modules]]:

|*Name*|*ModuleTypeID HEX*|*ModuleTypeID Decimal*|*Summary*|
--- | --- | --- | ---
|[[SwitchAdapter]]          |0x0000|0| Wraps an OpenFlow switch as a module.                                                      |
|[[SwitchRegistryModule]]   |0x0001|1| Provides detailed information about all switches in the network                            |
|[[DeviceModule]]           |0x0002|2| Knows about all devices in the network (excluding switches).                               |
|[[LinkDiscoveryModule]]    |0x0005|5| Finds out about links between switches.                                                    |
|[[TopologyModule]]         |0x0006|6| Provides a full topology of the network, including switches and links between them.        |
|[[StatisticsModule]]       |0x0008|8| Collects port- and tablestatistics from Switches                                           |

Furthermore we created these [[ZSDN Additional and Example Modules| Additional-and-Example-Modules]]:

*ZSDN C++ Modules:*

|*Name*|*ModuleTypeID HEX*|*ModuleTypeID Decimal*|*Summary*|
--- | --- | --- | ---
|[[ARPModule]]              |0x0003|3| Answers ARP-Requests directly to reduce flooding in the network.                           |
|[[SimpleForwardingModule]] |0x0004|4| Packets are forwarded to their destinations using PacketOut messages. (Layer 2 forwarding) |
|[[ForwardingModule]]       |0x0009|9| Installs routes based on layer-2 info(dst-mac).                                            |

*Other Modules:*

|*Name*|*ModuleTypeID HEX*|*ModuleTypeID Decimal*|*Summary*|
--- | --- | --- | ---
|[[LoggingModule|Administration_and_Logging]]|0x0010|16| Logs all zmf pub/sub traffic.                                     |
|[[RestAdminModule|Administration_and_Logging]]|0x0011|17| provides REST-interface for enabling and disabling modules in the network |
| Reserved for TeamZero |0x001*|16-31|Reserved for TeamZero |
| Reserved for HPMOM    |0x002*|32-47|Reserved for HPMOM |

## How To Write Your Own Module

All modules are derived from the _AbstractModule_-class. It provides a basic frame for each module.
In the /util folder you find the script _createNewModule.sh_ which you can run to create a new raw implementation of a module which you can extend afterwards.
The script will ask you for the name the module should carry and the unique id it should have, which must be given as hex, e.g. 0x0042.
Afterwards a folder with the provided module name will be created in the /modules/default folder. This folder will already contain a buildable project for your previously created module. 

Every module can define prototype-topics, information can be found [[here|Module_Interface]]

There will be some methods you may want to overwrite to achieve a desired behaviour.
Here are some proposals and examples how to do this:

### startup (enable())

First there is the enable()-method. This method is called when the module is enabled, meaning here is where code for start-up will have to be inserted.
Here you can subscribe to another module if you want to react to their (specific) messages. As an example the subscription to an IPV4 message from an SwitchAdapter:
<pre>
getZmf()->subscribe(switchadapter_topics::FROM().switch_adapter().openflow().packet_in().multicast_group(
                    i).ipv4().build(),
                                [this](const ZmfMessage& message, const ModuleUniqueId& sender) {
                                    // Do something in here (e.g. call a specific method like below)
                                    // handleIPv4SubscriptionMethod(message, sender);
                                });
</pre>

Do not forget to include the specific topics file. For example for the switchadapter_topics used above you would have to include
"#include <zsdn/topics/SwitchAdapter_topics.hpp>".

Another possibility is to request all existing modules of a certain kind that are enabled within ZMF, e.g. all SwitchAdapter-Instances
<pre>
std::list<std::shared_ptr<zmf::data::ModuleHandle>> moduleList = getZmf()->getPeerRegistry()->getPeersWithType(
            zsdn::MODULE_TYPE_ID_SwitchAdapter, true);
</pre>

### stopping the module (disable())

The disable()-method is called when the instance is disabled or stopped permanently. Every used memory space should be released in this method and running threads should be terminated for a clean shutdown.

## reacting to other modules

### publish/subscribe

You can subscribe to certain messages of other modules. The method you define will then be called every time u receive the message type you subscribed to.
For an example on how to subscribe refer to [[this|Home#startup (enable())]].
The following example will show how to process an IPv4 message:
<pre>
void YourModule::handleIPv4SubscriptionMethod(const zmf::data::ZmfMessage& message, const zmf::data::ModuleUniqueId& id) {
    // Unpack ZmfMessage which contains OpenFlow packet
    of_object_t* ofPacketIn = zsdn::of_object_new_from_data_string_copy(message.getData());

    of_octets_t ofPayload;
    of_packet_in_data_get(ofPacketIn, &ofPayload);
  
    uint8_t* payloadData = ofPayload.data;
    uint16_t payloadLength = ofPayload.bytes;
   
    Tins::EthernetII ethPacket(payloadData, payloadLength);
    of_packet_in_delete(ofPacketIn);
    
    //extract info from ethernetII
    Tins::PDU* innerPdu = ethPacket.inner_pdu();
    if (innerPdu == nullptr) {
        getLogger().warning("Received EthernetII Packet with invalid inner PDU.");
        return;
    }
    Tins::PDU::PDUType pduType = ethPacket.inner_pdu()->pdu_type();
    
    if(pduType==Tins::PDU::PDUType::IP) {//to be really safe that its ipv4
            Tins::IP* ipv4Packet = (Tins::IP*) ethPacket.inner_pdu();
            //now process the ipv4 the way you want
     }
}

</pre>

#### state changes (handleModuleStateChange())

The handleModuleStateChange()-method is called, when an other modules changes LifecycleState (meaning it is disabled, enabled or stopped). In this method one can define how to react to other modules.
As an example we print a message every time any instance of SwitchAdapter changes its LifecycleState.
<pre>
void YourModule::handleModuleStateChange(std::shared_ptr<zmf::data::ModuleHandle> changedModule,
                                                   zmf::data::ModuleState newState,
                                                   zmf::data::ModuleState lastState) {
    if (changedModule.get()->UniqueId.TypeId == zsdn::MODULE_TYPE_ID_SwitchAdapter) {
            printf("A SwitchAdapter changed State")
     }
}
</pre>

#### request/reply (handleRequest())

The handleRequest()-method is called when an other module sends a request to your module. Here you have to parse the request and act depending on the request type.
As an example here the processing of a dummy request:
<pre>
zmf::data::ZmfOutReply YourModule::handleRequest(const zmf::data::ZmfMessage& message,
                                                           const zmf::data::ModuleUniqueId& sender) {
    YourModule_Proto::Request request;
    bool parseSuccess = request.ParseFromArray(message.getDataRaw(), message.getDataLength());
    if (!parseSuccess) {
        return zmf::data::ZmfOutReply::createNoReply();
    }
    switch (request.RequestMsg_case()) {
        case YourModule_Proto::Request::kThisIsARequest: {
            YourModule_Proto::Reply reply;
            //set the reply-data if necessary
            zmf::data::MessageType topicsdReply_ = yourmodule_topics::REPLY().your_module().this_is_a_request().build();
            return zmf::data::ZmfOutReply::createImmediateReply(
                    zmf::data::ZmfMessage(topicsReply_, reply.SerializeAsString()));
            break;
        }
    }
    return zmf::data::ZmfOutReply::createNoReply();
}
</pre>

### communicating with other modules

#### publish/subscribe

You can publish messages through the ZMF. Every module that is subscribed to your message type under which the message is published will automatically receive the message.
Here an example of a module publishing a message:

<pre>
    YourModule_Proto::From messageContainer;
    YouryModule_Proto::From_YourModuleMessage* yourModuleMessage = new YourModule_Proto::From_YourModuleMessage();

    //set the data in yourModuleMessage if necessary
    messageContainer.set_allocated_your_module_message(yourModuleMessage);

    zmf::data::MessageType topic_ = yourmodule_topics::FROM().your_module().your_module_message().build();
    getZmf()->publish(
            zmf::data::ZmfMessage(topic_, messageContainer.SerializeAsString()));
</pre>

#### request/reply

You can use requests to get information directly from a specific other module. Therefore you have to create a request and check read the data from the reply, which you receive.
Here an example of a module doing a request:

<pre>
    zmf::data::MessageType topic_ = othermodule_topics::REQUEST().ther_module().a_request_type().build();
    OtherModule_Proto::Request request;

    OtherModule_Proto::Request_ARequestType* aRequestType = new OtherModule_Proto::Request_ARequestType();
    request.set_allocated_a_request_type(aRequestType);


    OtherModule_Proto::Reply reply;
    zsdn::RequestUtils::RequestResult requestResult =
            zsdn::RequestUtils::sendRequest(*getZmf(), request, reply, topic_,
                                            zsdn::MODULE_TYPE_ID_OtherModule,
                                            0);

    switch (requestResult) {
        case zsdn::RequestUtils::SUCCESS: 
            // read data from reply and process it however needed
            break;

        case zsdn::RequestUtils::NO_MODULE_INSTANCE_FOUND:
            //what you want to do on this failure type
            break;

        case zsdn::RequestUtils::TIMEOUT:
            //what you want to do on this failure type
            break;

        case zsdn::RequestUtils::REQUEST_SERIALIZATION_FAILED:
            //what you want to do on this failure type
            break;

        case zsdn::RequestUtils::RESPONSE_PARSE_FAILED:
            //what you want to do on this failure type
            break;
    }
</pre>

## Working with Eclipse

As the JMF requires Java 1.8 you should be using Eclipse Luna or newer, since Luna supports Java 1.8 out of the box. The Java parts of the ZSDN should be imported into Eclipse as Maven projects in the following order: JMF -> zsdn-proto -> RESTAdminModule. This will guarantee the dependencies referencing each other properly.

# Support

If you need help, don't hesitate to contact us:
contact.zsdn@gmail.com

# Participate

You have own ideas or plans concerning ZSDN? Share them with us!
Under the following links you may commit your pull requests:

ZMF:
https://github.com/zeroSDN/ZMF/compare

JMF:
https://github.com/zeroSDN/JMF/compare

ZeroSDN:
https://github.com/zeroSDN/ZSDN-Controller/compare

If you are new to github, read here about how to use a pull request:

https://help.github.com/articles/using-pull-requests/