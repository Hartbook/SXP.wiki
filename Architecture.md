
## Modules

* client : an html5-based GUI
* rest : a server, listening to requests and passing them to the controller
* controller : the main, instantiates everything, processes requests
* model : the database, the entities, their format, the managers for them
* crypt : signing, encrypting, hashing
* network : P2P
* protocols : for establishing contracts
* (resilience : for backing up data, possibly over the network)


## The Façade and Factory Design Patterns

### Façade

Each module (except for the JS client) is a package containing two subpackages:
* api : high-level access to the package services
* impl : the classes that implement the api

_The module must only ever be accessed via its api. This is the façade Design Pattern, which must be respected at all times._

### Factory

It is often the case that a module X needs to instantiate a class C from a module Y.

Example:

But module Y implements the class in Y/impl/C, certainly not in Y/api/C. Therefore we have a problem, how can X instantiate C whilst never transpassing into Y/impl? The solution is that X must call some create() method provided in Y/api instead. This create method will be made to return a class C.

Example:




## View-Controller

![](https://docs.google.com/drawings/d/1t7bdT2wAvOTiGoN1WVL0edrPOn16B7vSMnaARapf_1o/pub?w=958&h=196)

The GUI is a Javascript client done with AngularJS and Bootstrap.

## The Model

## The Decorator Design Pattern 

## The Whole