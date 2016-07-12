
## Modules

* client : an html5-based GUI
* rest : a server, listening to requests and passing them to the controller
* controller : the main, instantiates everything, processes requests
* model : the database, the entities, their format, the managers for them
* crypt : signing, encrypting, hashing
* network : P2P
* protocols : for establishing contracts
* (resilience : for backing up data, possibly over the network)


## The Facade and Factory Design Patterns

### Facade

Each module (except for the JS client) is a package containing two subpackages:
* api : high-level access to the package services
* impl : the classes that implement the api

_The module must only ever be accessed via its api. This is the façade Design Pattern, which must be respected at all times. _



## View-Controller

![](https://docs.google.com/drawings/d/1t7bdT2wAvOTiGoN1WVL0edrPOn16B7vSMnaARapf_1o/pub?w=958&h=196)

The GUI is a Javascript client done with AngularJS and Bootstrap.

## The Model

## The Decorator Design Pattern 

## The Whole