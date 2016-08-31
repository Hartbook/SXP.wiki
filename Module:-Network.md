
## Role

The **network** module provides all the networking services. It serves to:
 
* advertise the existence of some objects, whose full content is backed up by one or several peers.  
* It serves to search amongst these advertisements, and ask for the corresponding objects from the peers that back it up.  
* Demand modification of an object from a peer; perform such modifications yourself. (TO DO)

The **network** module is used by `controller.manager.NetworkManagerDecorator` in order to enforce all communication mechanisms.

## Technology


The **network** module is currently interfaced with **[JXTA](https://jxta.kenai.com/)** but has been designed to be interfaceable with any other p2p protocol. **JXTA** technology is a set of open protocols that allow any connected device on the network (smart phones, tablets, pc...) to communicate and collaborate in a P2P manner. JXTA peers create a virtual network where any peer can interact with other peers and resources directly even when some of the peers and resources are behind firewalls and NATs or are on different network transports.

## Overview

The most common and widely understood component of any P2P system is the **peer**. A peer is simply an application, executing on a computer device, that has the ability to communicate with other peers. For the entire system to work, it is fundamental  that  the  peer  have  the  ability  to  communicate  with  other  peers.

In SXP, one has to dissociate a **node**, a **peer** and a **user**. A **node** is associated with one physical server implementation on the p2p network. A **peer** is a logical node. It can be seen as a node with services. And a **user** is just a model item.

Another important object of SXP is the **advertisements**. When peers have services that they want to make known to the P2P network, they use an advertisement. It is a document that describes the **service** like an item, a peer or a user. It is sent by a peer to the network.

A **message** is a packet that contain a payload of formatted data. They are used by JXTA in pipes between peers for information exchange. Then, unlike advertisements, messages are sent to and received from given peers.



## Finding peers

For finding peers, JXTA will send a `PeerAdvertisement` on the local network and wait for answers 

JXTA découvre d'autre peer de manière assez automatique. Il va envoyer des messages en broadcast sur le réseau local et attendre des réponses.

Pour trouver des peers en dehors du LAN, il faut soit :

    Connaître un peer qui est déjà connecté à un réseau de Peers sur internet
    Ajouter manuellement l'adresse d'un peer.

De manière générale, les logiciels P2P utilisent la méthode du bootstrap : un fichier est disponible sur un serveur connecté à Internet, contenant une liste de Peers fiables pour se connecter au réseau.

Dans notre logiciel, nous avons une interface qui sert pour le réseau et JXTA : NetworkInterface Il nous faut pouvoir distribuer notre adresse ainsi que le port d'écoute, pour que d'autres puissent nous trouver. Pour cela, la méthode NetworkInterface.getBootStrapIp() nous retourne notre adresse IP publique suivit du port d'écoute de JXTA.

Au contraire, si vous connaissez l'adresse de quelqu'un, vous pouvez l'ajouter via NetworkInterface.boot(String adresse). La méthode attend une chaîne de caractères telle que : `tcp://adresse:port'

A savoir qu'il faut configurer son PC ainsi que son routeur si l'on souhaite que quelqu'un ajoute notre adresse. Cela n'est pas nécessaire dans le sens inverse. Si votre PC peut être contacté depuis l'extérieur, il peut devenir un Rendez-vous.

## Overview



The **network** module is based on the DHT (Distributed Hash Table) principle. Each peer is publishing it


## Sub-packages

* **api**: interfaces for the different network elements.
    * **api.annotation**: interfaces for the annotations that are include in the elements.
* **factories**: create the peer. A peer is a node with services and an application.
* **impl**: concrete implementations of the interfaces.
    * **impl.avertisement**: concrete implementations of the different advertisements.
    * **impl.jxta**: concrete implementations of the different network element with jxta objects.
    * **impl.messages**: concrete implementation of the message iterface.
* **utils**:

## factory

# More

