
# trix.app

The `trix.app` package is under construction and growing. It provides
application-level service such as:

  * Command line handlers
  * Config reading/editing
  * Console (command-line) interactive user interface
  * Event classes
 	* Plugins
  * Services


## trix.app.cline

The `cline` package provides a simple way to minimize clutter in a
__main__.py file.

Here's all the code in the trix/__main__.py:
```
from .app.cline import *
if __name__ == '__main__':
	cline.handle()
```

To list available commands try:

```
$ python3 -m trix help
```

Append an item from the "help" list to see details.
```
$ python3 -m trix help version
```

Of course, executing a command line item is just the same as though
they were all packed into the __main__.py file.
```
python3 -m trix help portscan
```



## trix.app.jconfig

The jconfig.JConfig class can help you create, read, edit, and save 
configuration files in JSON format. JConfig reads default app config
files in either AST or JSON format, but always saves files as JSON.
This allows us to place comments in the static default config files
that come with the package.


```python3
from trix.app.jconfig import *

# pass affirm='touch' when creating a new config file
c = JConfig('test.conf', affirm='touch')

# c.obj shows the config object's current value - it's an empty dict
c.obj

# use set to add a new configuration value "x"
c.set('x', [])
c.obj

# to discover what keys are available in an existing config file,
# use the `self.keys` property.
c.keys

# to edit the existing 'x' value, first select the 'x' item...
c.select('x')

# use the `sel` property to see what's in the selected object
c.sel

# use add to add items to the sel list
c.add(0,"fox")
c.add(1,"hound")
c.sel

# the first item in add is the index for list insertion
c.add(0,"granny")
c.sel

# to remove granny...
c.rmv(0)
c.sel

```


## trix.app.console

Console provides a (command-line) interactive user interface. Try
the "help", "plugins", and "wrappers" commands to see what's 
available.

NOTE: The "dir" plugin acts directly on commands entered in the
console. Try cd and ls to explore the file system.

ALSO: The 'calc' plugin does NOT act directly on commands. Enter,
for example, "calc 1+sin(1)" to get the result of that equation.

```
from trix.app.console import *
c = Console()
c.console()
```


## trix.app.event

Events defined in the app package include:

 * Event    : The basic event class - accepts *args and **kwargs
 * TextEvent: Parses a line of text - first word is command, the rest
              are arguments.
 * LineEvent: Parses lines with scanner so that "quoted strings",
              dicts, and lists can be accepted as arguments.


## trix.app.plugin

Plugins defined in the app package include:
 * Calc : Calulates equation results and temperature conversions 
          such as f2c and c2f.
 * Dir  : Handles commands cd (change directory), ls (list), and
          path (list current directory)


## trix.app.service

Currently, the only available service is for database access that
will work across threads. Some databases may not be able to handle
threads and this will make it work. It's currently not really in 
use and I'm currently really really sleepy. Maybe I'll document
it later.



