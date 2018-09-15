

# How to use IRC Connectivity

The `trix.net.irc` package provides a collection of classes that 
facilitate connection to and use of IRC servers. What's here is a
beginning - a very early start. Functionality is very limited, so
the intention of this documentation is simply to introduce what's
there and to - hopefully - more or less keep up with changes.


### UNDER CONSTRUCTION!

    *This package and it's documentation will likely change!*
    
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

```
from trix.net.irc import *
c = irc.client(config)

```

##### Configuration

The config argument may be given as a dict or as the file path 
to a JSON file. 

Currently, client configuration consists of a dict that contains
one key: `connections`. The `connections` key is a dict that holds
one or more IRCConnect object configurations.

Currently, connection configurations consist of the following key
values:

 * network : The name of the network to which you want to connect
 * encoding: The encoding expected by the network. default: "utf_8"
 * errors  : The error handler for invalid encoding
 * port    : 6667 (an integer)
 * host    : The server to which this connection will be attempted
 * user    : An irc username this connection should register with
 * nick    : The nickname this connection should register with
 * ident   : The "realname" field this connection should supply
 * owner   : A list of host masks for owners of this connection 
 * plugins : A dict containing configuration for plugins.

All of the above must be given as string except for `port` (an int),
`owner` (a list of strings) and `plugins` (a dict).

Currently, plugin configuration consists of a dict whose keys each
contain the configuration for a `trix.net.irc.plugin` object. The
plugin config dict keys need not match the name of the specified
plugin's module, but it's probably a good idea to stick to that
convention.


###### Config Example

For clarity, here's a complete bot configuration file, config.json

    {
      "connections" : {
        "botix" : {
          
          "network" : "YourNetwork",
          "encoding": "utf_8",
          "errors"  : "replace",
          "port"    : 6667,
          "host"    : "irc.YourServer.net",
          "user"    : "YourUsername",
          "nick"    : "YourNick",
          "ident"   : "YourName",
          
          "owner"   : ["whatever.your-hostmask.is"],
          
          "pi_interval" : 15,
          "plugins" : {
            
            "plugin" : {
              "plugin"  : "trix.net.irc.plugin.plugins.Plugins"
            },
            
            "announce" : {
              "plugin"  : "trix.net.irc.plugin.announce.Announce",
              "tags" : ['title']
            },
            
            "info" : {
              "plugin"  : "trix.net.irc.plugin.info.IRCInfo",
              "logpath" : "~/.cache/trix/irclog/undernet.IRCInfo"
            },
            
            "irclog" : {
              "plugin"  : "trix.net.irc.plugin.irclog.IRCLog",
              "logpath" : "~/.cache/trix/irclog/undernet.log",
              "logendl" : "\n",
              "logtime" : 45
            },
            
            "command" : {
              "plugin": "trix.net.irc.plugin.command.IRCCommand",
              "users" : ["ninebits.users.undernet.org"]
            }
          }
        }
      }
    }


Copy this to a new file "config.json" and replace the values as 
appropriate, then use the following code to start your bot:

```
from trix.net.irc import *
c = irc.client(config)

```
