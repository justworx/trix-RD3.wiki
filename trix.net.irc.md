

# trix.net.irc

The `trix.net.irc` package provides a collection of classes that 
facilitate connection to and use of IRC servers. Because of the
complexity of IRC connection, the `irc` package is best used with
a config file.

### UNDER CONSTRUCTION!

The `trix.net.irc` package is under construction and will almost
certainly undergo sweeping changes. Do not count on much of it
to remain the same from one push to the next. However, there are
some aspects of the package that are coming together in a way
that indicates some small measure of solidity, so I want to give
some discussion of those aspects now.

##### The `trix.net.irc` module

The `trix.net.irc` package module contains an `irc` class with
classmethods that simplify the launch and debugging of an irc 
bot client. The `trix.net.irc.irc_client` module defines an
`IRCClient` class which may contain one or more connections.

Launching a client is very simple, once the configuration file
is created. However, creating the configuration file requires
some understanding of what the `trix.net.irc.irc_connect` class
needs to make it's connections.
