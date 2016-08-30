(B): Bugs  
(F): Functionnalities


# Urgent

* Complete Wiki per module (F).

* Move managers into controller except basic manager (F).

* Refactor controller names according to Wiki (F).

* Strictly enforce Façade (F).

* _end()_ method for manager returns list of modified objects (F).

* _watchlist()_ method for manager returns list of watched objects (F).

* _refresh()_ method for managers. To republish advertisements for instance. (F).

* Move crypto stuff from Controller to ControllerManagerDecorator (F).

* Move resiliency stuff from Controller to ResilienceManagerDecorator (F).

* Move sigmatest.java into test/java/protocols/impl/sigma (B).

* Get multi-machine working on local network (B). 

# Long term

* Finalize client (F).

* Error feedback on client (F).

* Implement Delete objects (F).

* Better authentification Client/REST (F).

* Linux client no animations and sidemenu button doesn't work (B).

* Validate data systematically (F). Show violations at the level of GUI. 

* Systematize use of UserManagerInterface instead of EntityManager, and so on (F).

* Latency between two successive searches, since we are still waiting for results from the first (F).

* Improve, test resilience (F).

* Messaging (F).

* Protocols (F).

* More Tests, aim at 80% (F).

* Upgrade to Angular2 / Typescript

* Alternative version in React-native / Redux / Flow

# Student Projects

## Network

* uPNP, JXTA en dehors du réseau

* Switch everything to TomP2P

* Look for P2P solutions on Android

* Tests unitaires

## Client

* Feedback

* Load bar

* Linux compatibility

* Déploiement totalement intégré pour tous les OS

## Secured REST

* https between client and **rest**

* authentification of the client with the server, possibly using certification authority "let's encrypt"

## Protocols

* this contains a two-party contract signing protocol

* generalize to multi-party

* make a mini-controller for signing

* plug it to have it run using **network** multi-server single-machine

## Implement Messaging

* In **model/entity/** create Message.

* Create message managers

* Controller methods for searching/sending them

* Client GUI for that.

* Resiliency

* Security

## Improve Model

* Make sure it is called in the right way, through factories, favaouring Managers over SyncManagers

* Provide _whatchlist(), refresh()_, return value for _end()_

## Implement resilience
see old project