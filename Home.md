# ZeroSDN Wiki

Welcome to the Wiki of ZeroSDN.

Please select a topic from the **sidebar to the right**.

You are welcome to fix any errors you may encounter. Feel free to add content if you would like to contribute.

## Overview

Zero Software Defined Networking (ZSDN) is a modular based SDN controller. The software is fully distributed which means there are no central instances that control the whole network.
Instead it consists of multiple modules that are connected via ZMQ (see http://zeromq.org). The communication between modules is handled using google protobuffers. The execution of each module is controlled by an instance of the *Zero Module Framework*.

The *ZSDN ModuleFramework* controls the execution of a ZSDN module and connects it to the ZSDN system via ZMQ.
The ZMF is used by controller modules and switch adapter modules. 

![Overview](http://alki.square7.de/zsdn/MessageBus_modules.png)



