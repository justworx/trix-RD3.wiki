

# cheat sheet

There are some naming and usage conventions that I want to record
here to make it easier to remember how to use trix in the python
interpreter. Nearly everything in the trix package is still subject
to change. These conventions, however, probably will not - I've been
using them for far to long to change them now.


#### methods

The following is a list of methods that are available in many class
instances:

* status  - return a dict containing relevant status information
* display - print the status in JSON display format.


Not sure how to handle `start()` since there's a trix.start and a 
Runner.start. I guess just to say that trix.start() will accept any
callable object and will execute it once in a thread, while Runner
will repeatedly call its io() method until Runner.stop() is called.


###### start

Objects based on the Runner class (referred to here as "active" 
objects) also implement a `Runner.start()` method that calls the 
`Runner.io` method in a thread until `Runner.stop()` is called.

There's also a `trix.start()` method accepts a callable object as 
its argument. The callable will be executed in a new thread. There 
is no return value, so results (if any) must be handled by the 
callable as appropriate.


###### starts

Start the object in a thread and return the object.


###### shutdown

Any object associated with a socket should have a shutdown method
that stops running "active" objects and closes the connection.

Classes based on Runner are considered "active", while others should
be though of as "passive".

Examples include:

* Server is always active   - based on Runner (and sockserv).
* Client is always active   - based on Runner.
* Connect is always passive - based on sockcon.
* Handler is always passive - based on sockwrap.




