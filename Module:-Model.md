
## Role

The **model** module describes all the data types, the different formats that they may need to take, whether they should be signed or not, etc. It also provides the database that records them. It provides the basic manager that deals with saving/modifying/searching for objects in the database.

## **api**

## **factory**

# More

## **persistence**

See also [[Architecture]]. 

The subpackage **persistence** provides the basic manager that deals with saving/modifying/searching for objects in the database. This basic manager is synchronous: modifying the database takes immediate effect, searching the database leads to immediate results. However, you have to take into account two things:
* in order to modify a database, you need to take the lock upon it, so that no one else enters, and then release it when you are finished;
* often you have a java object living in the RAM, which is also saved in the database. Instead of modify the database every time whenever you modify the java object in the RAM, it would be nice if this could happen automatically.  
These two considerations lead to the idea there are java objects in the RAM that are being `watched'. If you want to modify them, you should take the lock on the database, modify the objects in the RAM (which will automatically produce the same change in the database), and release the lock.



## **entity**

The subpackage **entity** which describes the data types of the application, together with annotations on each attributes to specify:
* the expected formats (e.g. @NotNull)
* whether this must be serialized, via JPA, when placed in the database (e.g. @Lob)
* how to wrap it in JSON forma, via JsonTool, when the controller needs it  (e.g. @JsonFormat/@JsonDeserialize)

Here is an example illustrating this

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


Checking the formats is done by the EntityValidator class.


