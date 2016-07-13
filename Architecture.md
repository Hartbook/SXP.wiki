
## Modules

* **client** : an html5-based GUI
* **rest** : a server, listening to requests and passing them to the controller
* **controller** : the main, instantiates everything, processes requests
* **model** : the database, the entities, their format, the managers for them
* **crypt** : signing, encrypting, hashing
* **network** : P2P
* **protocols** : for establishing contracts
* **resilience** : for backing up data, possibly over the network)


## Respect the modularity

Each module (except for the JS client) is a package containing several subpackages:
* _**api** : high-level, public access to the package services_
* _**factory**: high-level, public access to the objects_
* **impl** : a particular implementation of the api
* **base** : what is common to all implementations of the api
* **utils** : auxiliary classes

### Façade Design Pattern

_The module services must only ever be accessed via its api and factory. This is the façade Design Pattern, which must be respected at all times._

### Factory Design Pattern

It is often the case that a module X needs to instantiate a class C from a module Y.

> Example: the module controller may need a Hasher, whose interface is described crypt/api

But module Y implements the class in Y/impl/C, certainly not in Y/api/C. 

> Example: the implementation class is crypt/impl/hasch/SHA256Hasher

Therefore we have a problem, how can X instantiate C whilst never transpassing into Y/impl? The solution is that X must call some create() method provided in Y/factory instead. This create method will be made to return a class C.

> Example: the class crypt/factory/HasherFactory provides createDefault() and create("SHA256")


_The module classes must only ever be accessed via factory. The Factory Design Pattern, must be used whenever needed to maintain modularity._


## View-Controller

![](https://docs.google.com/drawings/d/1t7bdT2wAvOTiGoN1WVL0edrPOn16B7vSMnaARapf_1o/pub?w=958&h=196)

The GUI is a Javascript client done with AngularJS and Bootstrap.
The **rest** module is very generic and easy to use, see [[CommandLine]].
It passes on the requests to the **controller**. 

## The Core

![](https://docs.google.com/drawings/d/1aG7-GEinTndgrMdW29MwbyoXAZ81pTgpU_Nllx-tQws/pub?w=935&h=447)

The **controller** has the main, which instantiates everything, and processes/dispatches requests. In the simplest form it would just pass them on to the **model**. But here the **controller/managers** allow for further processing which may have to do with **crypt** (encryption/signing), **network** (P2P), **resilience** of the data. Contract signing, done by **protocols**, is still experimental.


## The Decorator Design Pattern 

