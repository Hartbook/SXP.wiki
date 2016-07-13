
## Role

The **controller** module is at the heart of the SXP application. Almost all the other modules are generic and could be used for other things. But this one orchestrates them so as to get SXP. 

It has the main, which instantiates everything.

It also processes and dispatches requests that come from the **rest** module. 

In a traditional MVC architecture, the controller would just pass the requests to the **model**. But here the **controller/managers** are piled up on top of the basic manager provided by the **model**, allowing for further processing.

## api

## factory

# More

## **managers**

See also [[Architecture]], [[Module:-Model]].

A manager is what deals with saving/modifying/searching for objects across the network/database. It also assumes a fair amount of processing via decorators.

At the level of the controller, the manager needs to be asynchronous: writing is but sending on a network, searching may eventually produce a result, but we will be notified when this happens. 

However, you have to take into account two things:
* If a database is in the loop, you may need to take the lock upon it, and then release it when you are finished;
* often you have a java object living in the RAM, which is also somewhere on the network/database. Instead of having to manually inform the network/database every time whenever you modify the java object in the RAM, it would be nice if this could happen automatically.  

These two considerations lead to the idea there are java objects in the RAM that are being 'watched'. If you want to modify them, you should take a lock, modify the objects in the RAM (which will automatically produce the same changes across the network/database), and release the lock.

Thus, here is the interface of a Manager:
* _begin():_ take the lock
* _persist(e):_ add an entity _e_ to the watch list and save it. This should be done between _begin()_ and _end()_.
* _e=find...(..., l):_ search for an entity. If successful, Listener will be notified and object added to watchlist. This should be done between _begin()_ and _end()_.
* _end():_ release the lock and return the list of entities concerned by the changes. 
* _watchlist():_ return the list of entities that are being watched. 
* _refresh():_ for periodic maintenance.

Here is basic use case

    em.find...(ManagerListener l); //retrieve stuff
    Class Listener {
        notify(User u){ //called once the user is retrieved
        em.begin()
        u.setNick("toto")
        em.end()
    }