## Role
The **network** module provides all the networking services. It serves to:

advertise the existence of some objects, whose full content is backed up by one or several peers.
It serves to search amongst these advertisements, and ask for the corresponding objects from the peers that back it up.
Demand modification of an object from a peer; perform such modifications yourself. (TO DO)
The **network** module is used by `controller.manager.NetworkManagerDecorator` in order to enforce all communication mechanisms.

## Technology
The **network** module is currently interfaced with [JXTA](http://www.oracle.com/splash/kenai.com/decommissioning/index.html) but has been designed to be interfaceable with any other p2p protocol. **JXTA** technology is a set of open protocols that allow any connected device on the network (smart phones, tablets, pc...) to communicate and collaborate in a P2P manner. JXTA peers create a virtual network where any peer can interact with other peers and resources directly even when some of the peers and resources are behind firewalls and NATs or are on different network transports.