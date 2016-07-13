
## Role

## api

## factory

# More

The **model** module contains a subpackage **entity** which describes the data types of the application, together with annotations on each attributes to specify:
* the expected formats (e.g. @NotNull)
* whether this must be serialized, via JPA, when placed in the database (e.g. @Lob)
* how to wrap it in JSON forma, via JsonTool, when the controller needs it  (e.g. @JsonFormat/@JsonDeserialize)

