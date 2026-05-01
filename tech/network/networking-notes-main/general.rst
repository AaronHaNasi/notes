#######
General
#######

Distributed applications - program that runs on multiple computers
simultaneously (over a network)

Socket Interface - set of instructions on how one end system talks to another
end system 

edge networks - end systems that are connected to the internet, as opposed to
core networks

* Systems are divided into categories, **clients** and **servers**

  * clients - tend to be desktops, laptops, smartphones, etc. Can also be
    servers that are being served by other servers

  * servers - powerful machines that store and stribute web pages, stream video,
    relay email and so on, provide services to clients. Reside in data centers

* Access Networks - A network that physically connects an end system to the
  first router, aka edge router

  * DSL - Digital subscriber line

    * Assymetric access

  * Cable

    * HFC - hybrid fiber coax, cabling uses both fiber and coaxial cable

    * also assymetric

Assymetric access - When downstream and upstream speeds are different 

core network - made up of packet switches and links that interconnect internet
end systems. 

Networks communicate over physical medium, which can be guided or unguided.
Guided media is along a solid medium such as cables and unguided is over waves
such as wifi. 


******
TCP/IP
******

TCP - Transmission Control Protocol

IP - Internet Protocol

Collectively, these two are known as TCP/IP

TCP
===

* ordered

UDP
===

* connectionless

* not ordered


Communication links
===================

Packet Switches
===============

Main two types

* Routers

  * Used in network core

* link-layer switches

  * Used in access networks

  Route/path - sequence of communication links and packet switches traversed by
  packet(s) when sending between end systems

end systems exchange messages, which are broken up into packets

store-and-forward transmission - packet switche recieves entire packet before it
begins transmitting the first bit of the packet to outbound link

output buffer/queue - stores packets that router is about to send to link,
important when an arriving packet needs to be transmitted, byt link/router is
busy transmitting a different packet, it is stored in queue/buffer. This can
result in queing delays. If buffer/queue is full, packet loss occurs

packet forwarding - 

forwarding table - maps destination addresses to router outbound link

circuit switched networks - allow for communication between end systems to be
reserved. Used in telephone networks. Allows for communication to be done at a
consistent rate once reserved - this reservation is called a circuit. Reserved
links can handle simultaneous connections

downside of circuit switched networks is that they can be inefficient when
connection is held but idle - these are called silent periods

frequency division multiplexing fdm - method of implementing circuit in link.
primarily used for analog connections, divides channel into frequency ranges.
Signals can transmit simultaneously on different frequency bands, but bands
cannot be dynamically allocated. 

time division multiplexing tdm - method of implementing circuit in link

Types of Delays
---------------

* Nodal Processing Delay
  
  * Occurs when communications between router and link, and router is already
    transmitting packet when recieving new packet. 

* Queing Delay

  * Delay when other packets are queued up 

  * Order of microseconds to milliseconds

* Transmission Delay

  * the time it takes for all of packets bits transmit packets over physical link 

  * order of microseconds to milliseconds

* Propogation Delay

  * the time it takes for all packets ot have propogated to the next link
    (router)

  * order of microseconds to milliseconds

  * subtly different from transmission delay - transmission has to do with how
    long it takes for the sender to send the packets, and propogation has to do with how long it takes for
    the recieving router to have all the packets

* Total Nodal Delay

  * combined delay time of all types of delay

* Processing Delay - the time required to examine packet header and determine
  where to direct packet. includes time needed to check for bit level errors.
  Tends to be in the order of microseconds or less 

Protocol Layers
===============

Layer - structure and design of network protocols

Generally each network protocol can be designated to a layer

Advantage of layers is that modifying each (protocol) layer doesn't impact how the rest of
the layers run.

Layers can be distributed to multiple pieces of hardware

Layers are more abstract concepts that concrete - useful in understanding how
network operates.

Some researchers and engineers are opposed to layering -

* some feel that it duplicates functionality

  * Example: many parts of the layer handle error recovery, unnecessary
    redundancy

* Functionality at one layer may require information from another layer -
  violates principle of layers

layer can be implemented in software, hardware, or combinati0on of two

Five Layer Internet Protocol IP Stack
-------------------------------------

**From highest to lowest -**

Protocols together are called protocol stack

Application
^^^^^^^^^^^

Where network applications reside

Almost always in software end of systems

Protocols here exchange packets of information with application in another end
system - packets of information here are referred to as messages

Inculdes - 

* **HTTP**

  * Hyper text transfer protocol

  * web document requewst and transfer

* **SMTP**

  * Transfer of email messages

* **FTP**

  * File transfer protocol

  * Pretty much does what it describes, transfers files between two end systems

* **DNS**

  * Domain Name System

  * Does domain name lookup - matches domain names to IP addresses and visa
    versa

Transport
^^^^^^^^^

Almost always in software end systems

Includes protocols



Network
^^^^^^^

Combination of hardware and software

Data Link
^^^^^^^^^

Almost always in hardware


Physical
^^^^^^^^

Almost always in hardware



