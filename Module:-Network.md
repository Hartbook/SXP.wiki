
## Role

The **network** module provides all the networking services.

Currently this is implemented using JXTA.

It serves to 
* advertize the existence of some objects, whose full content is backed up by one or several peers.  
* It serves to search amongst these advertizements, and ask for the corresponding objects from the peers that back it up.  
* Demand modification of an object from a peer; perform such modifications yourself. (TO DO)

The **network** module is used by `controller.manager.NetworkManagerDecorator` in order to enforce all communication mechanisms.

## Subpackages

* **api**: interfaces for the different network elements.
    * **api.annotation**: interfaces for the annotaions that are include in the elements.
* **factories**: create the peer. A peer is a node with services and an application.
* **impl**: contains the concrete implementations of the interfaces.
    * **impl.avertisement**:
    * **impl.jxta**:
    * **impl.messages**:
* **utils**:



## factory

# More

