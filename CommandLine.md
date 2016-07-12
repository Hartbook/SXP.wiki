## What is this?

You may want to test your module at runt-time, by trowing commands at it and see what they return.  
But these commands may not be accessible via the current javascript GUI. And it may be useless, and lengthy, to to develop a GUI for that.
  
There is a faster way: you can quickly set up things so that the method may be called directly, manually, at run-time, with whatever arguments. This is what we call command-line.

Actually, you will type your method calls in the browser, as a query. The rest module will map the query to your ModuleCommander, which in turn will make the appropriate instantiations and the call to the method to be invoked, to give you back a String.

In what follows, we show, as an example, how to set up a direct access to the hasch function of the crypt module. 

## Creating a ModuleCommander in the controller module

Create src/main/java/controller/CryptCommander.java according to the following conventions: 

    package controller;

    import javax.ws.rs.GET;
    import javax.ws.rs.Path;
    import javax.ws.rs.PathParam;
    import javax.ws.rs.Produces;
    import javax.ws.rs.core.MediaType;

    import crypt.api.hashs.Hasher;
    import crypt.factories.HasherFactory;
    import rest.api.ServletPath;

    @ServletPath("/command/hash/*")
    @Path("/")
    public class CryptCommander {
	
    	@GET
    	@Path("/{input}")
    	@Produces(MediaType.APPLICATION_JSON)
    	public String hash(@PathParam("input") String input) {
    		Hasher hasher = HasherFactory.createDefaultHasher();
    		return new String(hasher.getHash(input.getBytes()));
    	}
    }


## Use you new command via a browser

URL: localhost:8080/command/hash/helloworld




