## What is this?

You may want to test your module at runt-time, by trowing commands at it and see what they return.  
But these commands may not be accessible via the current javascript GUI. And it may be useless, and lengthy, to to develop a GUI for that.
  
There is a faster way: you can quickly set up things so that the method may be called directly, manually, at run-time, with whatever arguments. This is what we call command-line.

Actually, you will type your method calls in the browser, as a query. The rest module will map the query to your ModuleController, which in turn will make the appropriate instantiations and the call to the method to be invoked, to give you back a String.

