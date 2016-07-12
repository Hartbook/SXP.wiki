
## Modules

* **client** : an html5-based GUI
* **rest** : a server, listening to requests and passing them to the controller
* **controller** : the main, instantiates everything, processes requests
* **model** : the database, the entities, their format, the managers for them
* **crypt** : signing, encrypting, hashing
* **network** : P2P
* **protocols** : for establishing contracts
* (**resilience** : for backing up data, possibly over the network)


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
The rest module is very generic and easy to use, see [[CommandLine]].

## The Model

The **model** module contains a subpackage **entity** which describes the data types of the application, together with annotations on each attributes to specify:
* the expected formats (e.g. @NotNull)
* whether this must be serialized, via JPA, when placed in the database (e.g. @Lob)
* how to wrap it in JSON forma, via JsonTool, when the controller needs it  (e.g. @JsonFormat/@JsonDeserialize)



    
    
    package model.entity;
        import ...
    @XmlRootElement //convertible to XML or JSON
    @Entity //convertible via JPA
    public class Item {
    	@XmlElement(name="title")
    	@NotNull
    	@Size(min = 3, max = 255)
    	private String title;
    	
    	@XmlElement(name="createdAt")
    	@NotNull
    	@Temporal(TemporalType.TIMESTAMP) //specify database date format
    	@JsonFormat(shape=JsonFormat.Shape.STRING, pattern="dd-MM-yyyy") //specify JSON date format
    	private Date createdAt;

    	@XmlElement(name="pbkey")
    	@NotNull
    	@Lob //This is too big for the database and so it needs to be serialized
    	@JsonSerialize(using=controller.tools.BigIntegerSerializer.class) //how to serialize
    	@JsonFormat(shape=JsonFormat.Shape.STRING)
    	private BigInteger pbkey;
        ...
    }








## The Decorator Design Pattern 

## The Whole