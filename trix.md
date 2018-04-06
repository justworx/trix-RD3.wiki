
# trix

The `trix` package is a python programming library. It has been 
tested in python versions 2.7.12 and 3.5.2 on a linux operating
system.

The package is released under the GNU Affero General Public License. 
Please be sure you understand the license agreement before using this
software. You should have received a copy of the GNU Affero General 
Public License along with the `trix` python package or software that 
includes it. If not, see: <https://www.gnu.org/licenses/>.



## trix module

The `trix` package module defines features integral to submodules: 
object, process, and thread creation; debugging/exception handling; 
and general utility. The primary goals are: ease of use; cross-version,
cross-platform compatability; strong unicode support; usability in the
interpreter, scripts, applications, and from the command line; and 
low memory use.

It is intended to work as a central core from which a variety of 
needs may be met conveniently and at optimal speeds.



#### Imports

The `trix` module imports five python modules vital to its most basic
operation:

    import json, sys, time, traceback, [thread | _thread as thread]
    
Note that the threading module for the running version of python is  
imported into the `trix.__init__` module as `thread`.

Package modules typically import * from containing packages, so the
modules, classes, methods, functions, and variables defined here are
available to most internal modules.



#### Global Definitions

    AUTO_DEBUG = True           # enable extended error formatting
    DEF_ENCODE = 'utf8'         # default encoding across package
    DEF_INDENT = 2              # default text-formatting indentation
    DEF_CONFIG = "~/.config/%s" # default 
    DEF_LOGLET = "./loglet"     # base filename for debug logs
    VERSION    = 0.0000         # version is formatted as float



#### Types

For compatibility between python 2 and 3, the following type names are
defined (if they don't already exist):

    basestring = unicode = str
    unichr = chr

When running python versions earlier than 2.6, the bytes type is also
defined:

    bytes = str

On systems not compiled with wide character support, the unichr type
is forced to allow assignment of wide characters (so as to support
comparison in data.udata).



# trix

The `trix` package is a python programming library with a great set of
features that can help you produce powerful applications.

The package is released under the GNU Affero General Public License. 
Please be sure you understand the license agreement before using this
software. You should have received a copy of the GNU Affero General 
Public License along with the `trix` python package or software that 
includes it. If not, see: <https://www.gnu.org/licenses/>.



## trix module

The `trix` package module defines features integral to submodules: 
object, process, and thread creation; debugging/exception handling; 
and general utility. The primary goals are: ease of use; cross-version,
cross-platform compatability; strong unicode support; usability in the
interpreter, scripts, applications, and from the command line; and 
low memory use.

It is intended to work as a central core from which a variety of 
needs may be met conveniently and at optimal speeds.



#### Imports

The `trix` module imports five python modules vital to its most basic
operation:

    import json, sys, time, traceback, [thread | _thread as thread]
    
Note that the threading module for the running version of python is  
imported into the `trix.__init__` module as `thread`.

Package modules typically import * from containing packages, so the
modules, classes, methods, functions, and variables defined here are
available to most internal modules.



#### Global Definitions

    AUTO_DEBUG = True           # enable extended error formatting
    DEF_ENCODE = 'utf8'         # default encoding across package
    DEF_INDENT = 2              # default text-formatting indentation
    DEF_CONFIG = "~/.config/%s" # default 
    DEF_LOGLET = "./loglet"     # base filename for debug logs
    VERSION    = 0.0000         # version is formatted as float



#### Types

For compatibility between python 2 and 3, the following type names are
defined (if they don't already exist):

    basestring = unicode = str
    unichr = chr

When running python versions earlier than 2.6, the bytes type is also
defined:

    bytes = str

On systems not compiled with wide character support, the unichr type
is forced to allow assignment of wide characters (so as to support
comparison in data.udata).



#### Debug Mode

When AUTO_DEBUG is True, the `imp.reload` method is imported to trix
as `reload` and the default exception handler is redefined to display
exception data in a more readable JSON-Display format (which is kind
of important, since `trix` packs really a lot of data in exceptions).



### trix class

The `trix.trix` class provides general basic utility described here in 
four main areas:

 * object creation
 * thread and process control
 * often-needed general utility
 * debugging and error handling




#### object creation

The `trix` classmethods for creating objects - including modules, 
values, and class instances of all kinds - is easy to use once you 
understand the concepts.

The `trix` package may reside at the root of the current working
directory or inside another package - either way, it's object creation
methods will work. The object creation methods are:

 * module   - return an external module, eg. 'socket'
 * nmodule  - return an internal module, eg. 'fmt.JSON'
 * create   - return an external object, eg. 'socket.socket'
 * ncreate  - return an internal object, eg. 'fmt.JSON'
 * value    - return external values,    eg. 'socket.AF_INET'
 * nvalue   - return internal values,    eg. 'fmt.JSON'

Notice that the methods for creating modules, class instances, and 
values are each mirrored by a method of the same name but prefixed 
with an "n". The "n" denotes that the given path will be internal to
the trix library. All calls to create internal modules, values, and
methods are made using the n-prefixed version. Calls to external 
modules or builtin objects/functions are made using one of the above
methods that is *not* prefixed with an "n".

The n-prefix methods simply prefix a given class path string with the 
value returned by the `innerpath` classmethod, as is shown in the next
section.


##### `innerpath` classmethod

    @classmethod
    def innerpath(cls, innerPath=None):

This method prefixes `innerPath` with any containing packages.

It returns a dot-separated string, `innerPath`, prefixed with any 
packages that contain this module. If the optional `innerPath` is 
None, the path to (and including) this package is returned.


```python3
import trix
trix.innerpath("net.url")
trix.innerpath()
```

    >>>
    >>> import trix
    >>> trix.innerpath("net.url")
    'trix.net.url'
    >>> trix.innerpath()
    'trix'
    >>>




##### `module` classmethod

    @classmethod
    def module (cls, path):

Returns a module given a string path. Specified module may be external
to the package in which this class is defined.

The given path must be a dot-separated string, the elements of which
are package(s) starting with the root package, and a module.

```python3

import trix
s = trix.module("socket")
print (s)

```

    >>> import trix
    >>> s = trix.module("socket")
    >>> print (s)
    <module 'socket'>
    >>> 




##### `nmodule` classmethod

    @classmethod
    def nmodule (cls, innerPath):

Returns a module given `innerPath`. Specified module must be inside
this package. Again, the given path must be a dot-separated string, 
starting with a sub-package within this package, followed by the
module you intend to import.

```python3

import trix
m = trix.nmodule("net.url")
print (m)

```

    >>> 
    >>> import trix
    >>> m = trix.nmodule("net.url")
    >>> print (m)
    <module 'trix.net.url'>
    >>> 

    #
    # NOTE: This classmethod is a shortcut for the following:
    #
    m = trix.module(trix.innerpath("net.url"))




##### `create` classmethod

    @classmethod
    def create (cls, path):

Create and return an object specified by argument `path`. The 
dot-separated path must begin with the path to the desired module. 
It must be suffixed with a name of a class defined in the specified 
module. (Eg, 'package.subpackage.module.ClassName')

Any additional arguments and keyword args will be passed to the
class's constructor.

Use the `create` method to create objects defined in external modules,
particularly in cases where the need for such an object isn't always
guaranteed. This helps keeps memory use to a minimum.


```python3

import trix
trix.create('trix.fs.Path')
trix.create('str', "Hello, World!")

```

    >>> trix.create('trix.fs.Path')
    <class 'trix.fs.Path'>
    >>> trix.create('str', "Hello, World!")
    'Hello, World!'



##### ncreate classmethod

    @classmethod
    def ncreate(cls, innerPath, *a, **k):

Create and return an object specified by argument `innerPath`.
The dot-separated path must start with the path to the desired
module within this package (but NOT prefixed with the name of
this package). It must consist solely of the name of a class 
defined in the specified module. Eg, 'net.server.Server'.

Any additional arguments and keyword args will be passed to the
class's constructor.

The `ncreate()` method is used from within this package. For creation  
of objects external to this package, use the `create()` method.

```python3
import trix
m = trix.ncreate('util.mime.Mime', "test.txt")
m.mimetype
```

   
    >>> m = trix.ncreate('util.mime.Mime', "test.txt")
    >>> m.mimetype
    'text/plain'
    >>>



##### value classmethod

    @classmethod
    def value(cls, pathname, *a):

Returns a module, class, function, or value, as specified by the
string argument `pathname`. If an additional arg is appended, it
must name a class, method, function, or value defined within the 
object specified by preceeding portions of the `pathname` spec.

```python3
import trix

# to load a method from a class, specify the method name
b64encode = trix.value('trix.util.compenc.b64', 'encode')
b64encode(b"Hello, world!")

# load a class
b64 = trix.value('trix.util.compenc.b64')
b64.decode(b'SGVsbG8sIFdvcmxkIQ==')
```

    >>> b64encode = trix.value('trix.util.compenc.b64', 'encode')
    >>> b64encode(b"Hello, world!")
    b'SGVsbG8sIFdvcmxkIQ=='
    >>> 
    >>> b64 = trix.value('trix.util.compenc.b64')
    >>> b64.decode(b'SGVsbG8sIFdvcmxkIQ==')
    b'Hello, world!'
    >>> 



To retrieve values from modules, specify a module as the first 
argument and a variable as the second.

```python3
import trix
trix.value('socket', 'AF_INET')
```

    >>> trix.value('socket', 'AF_INET')
    <AddressFamily.AF_INET: 2>
    >>> 


If more than one object is specified, trix.value returns a tuple

```python3
import trix
trix.value('socket', "AF_INET", "SOCK_STREAM")
```

    >>> trix.value('socket', 'AF_INET')
    <AddressFamily.AF_INET: 2>
    >>> 
    >>> trix.value('socket', "AF_INET", "SOCK_STREAM")
    (<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_STREAM: 1>)
    >>>




##### nvalue classmethod

    @classmethod
    def value(cls, pathname, *a):

Like `value`, but pass the inner path instead of full path.

```python3
import trix
trix.nvalue("util.compenc.b64").encode(b"Hello, World!")
trix.nvalue("util.compenc.b64").decode(b'SGVsbG8sIFdvcmxkIQ==')
trix.nvalue("util.compenc.b64", "decode")(b'SGVsbG8sIFdvcmxkIQ==')
```

    >>> trix.nvalue("util.compenc.b64").encode(b"Hello, World!")
    b'SGVsbG8sIFdvcmxkIQ=='
    
    >>> trix.nvalue("util.compenc.b64").decode(b'SGVsbG8sIFdvcmxkIQ==')
    b'Hello, World!'



#### process/thread creation


##### start classmethod

    @classmethod
    def start (cls, x, *a, **k):

Start executable object `x` in a new thread, passing any given *args 
and **kwargs.

```python3
import trix
s = trix.ncreate('net.server.Server', port=9999)
trix.start(s.run)
s.running

# note that the default server handler echos whatever text is received
c = trix.ncreate('net.connect.Connect', 9999)
c.write('What did I say?')
c.read()
```

    >>> s = trix.ncreate('net.server.Server')
    >>> trix.start(s.run, port=9999)
    >>> s.running
    True
    >>>
    >>> c = trix.ncreate('net.connect.Connect', 9999)
    >>> c.write('What did I say?')
    >>> c.read()
    'What did I say?'
    >>>



##### popen classmethod

    @classmethod
    def popen (cls, *a, **k):

Open a subprocess and return a Popen object created with the given
args and kwargs. This functions exactly as would creating a Popen
class directly, except that stdout and stderr are enabled by default.

The return value is a Popen object. Use its communicate() method
to read results of the command.


```python3
import trix
p = trix.popen("ps")
print (p.communicate()[0].decode(trix.DEF_ENCODE))
```

    >>> p = trix.popen("ps")
    >>> print (p.communicate()[0].decode(trix.DEF_ENCODE))
      PID TTY          TIME CMD
    10766 pts/0    00:00:00 bash
    13723 pts/0    00:00:00 python3



##### process classmethod

    @classmethod
    def process (cls, path, *a, **k):

Create a new `Process` object and use it to open, communicate with, 
and control a remote process. The `Process` class is quite specialized
to run certain objects from the `trix` package as remote applications
and so are typically created using the `trix.nprocess` method. It is,
however, quite flexible and will open, control, and communicate with
objects of any class that meet its requirements.

1. The first requirement is that the remote process must either begin
   looping on creation or must have some public method that loops 
   until the process is finished.
2. The second requirement is a bit more flexible: The `Process` class
   sends an integer as keyword argument "cport" specifying a socket
   port through which the remote process may connect to communicate.
   Though it may be ignored, there is no way for the `Process` object
   to query or control the remote process unless the object running in
   the remote process makes this connection and respond to commands 
   and queries.

Remember that the `trix.process` classmethod must be given the full
class path to objects that would run remotely. From the directory that
contains the trix package, the following example should work:


```python3
import trix
p = trix.process('trix.net.server.Server', 9999).launch('run')

# note that the default server handler echos whatever text is received
c = trix.ncreate('net.connect.Connect', 9999)
c.write('What did I say?')
c.read()

# a nice view of the remote object's status
p.rdisplay()

p.stop()
```



##### nprocess classmethod

    @classmethod
    def nprocess (cls, path, *a, **k):

Like `process`, but pass the inner path instead of full path.


```python3
import trix
p = trix.nprocess('net.server.Server', 9999).launch('run')
p.writeline('ping')
p.writeline('status')

p.readline()
p.readline()

p.stop()
```






### general


##### path classmethod

    @classmethod
    def path(cls, *a, **k):

Return a new `fs.Path` object with given args and kwargs, providing 
access to nearly all the functionality of the `fs` package.

```python3
import trix
f = trix.path("test.txt", affirm='touch').wrapper()
t = f.read()
if not t:
  f.write('Let There Be Text!\n')

r = trix.path("test.txt").reader()
print(r.readline())
```

    >>> f = trix.path("test.txt", affirm='touch').wrapper()
    >>> t = f.read()
    >>> if not t:
    ...   f.write('Let There Be Text!\n')
    ... 
    >>> r = trix.path("test.txt").reader()
    >>> print(r.readline())
    b'Let There Be Text!\n'
    >>> 



##### kcopy classmethod

    @classmethod
    def kcopy(cls, obj, keys):

Creates a subset of dict keys in order to select only desired (or 
allowed) keyword args before passing to functions and methods. 
Argument `keys` may be passed as a space-separated string. If the
dict object contains spaces or non-string keys, pass `keys` as a list.

```python3
import trix
d = dict(bytestr=b"encode me!", encoding="utf-8", errors="strict")
print (trix.kcopy(d, "encoding errors"))
```

    >>> d = dict(bytestr=b"encode me!", encoding="utf-8", errors="strict")
    >>> print (trix.kcopy(d, "encoding errors"))
    {'errors': 'strict', 'encoding': 'utf-8'}


Many trix package methods accept keyword argements for more
than one function called within a method. This is a convenient way to 
retrieve a set of key/value pairs containing only the subset of values
expected by any given function within such a method.



##### kpop classmethod

    @classmethod
    def kpop(cls, obj, keys):

Remove and return a set of `keys` from given dict. Argument `keys`
may be passed as a space-separated string. If the dict object 
contains non-string keys, pass `keys` as a list. 

NOTE: The dict `obj` that you pass to this method is affected.
      Specified keys will be removed and returned in a separate
      dict.

```python3
import trix
d1 = dict(a=1,b=9,c=4,d='light',e='mc2')
de = trix.kpop(d1, 'd e') # pop the d and e keys
de
d1
```


    >>> d1 = dict(a=1,b=9,c=4,d='light',e='mc2')
    >>> de = trix.kpop(d1, 'd e') # pop the d and e keys
    >>> de
    {'e': 'mc2', 'd': 'light'}
    >>> d1
    {'b': 9, 'c': 4, 'a': 1}





### display/debug


##### display classmethod

    @classmethod
    def display(cls, data, **k):

Print json data in display format.

```python3
import trix
d = dict(how=2, display='data')
trix.display(d)

# try alternate formats 
trix.display(d, fmt="fmt.List", tsep=":")
```

    >>> import trix
    >>> d = dict(how=2, display='data')
    >>> trix.display(d)
    {
      "display": "data",
      "how": 2
    }
    >>> trix.display(d, fmt="fmt.List", tsep=":")
    how:      2     
    display:  "data"
    >>> 



#### debug classmethod
  
    @classmethod
    def debug(cls, debug=True, showtb=True, **k):

Enable or disable debugging and formatted traceback.

The trix.dev module defines a Debug class that, when activated, 
reformats exceptions such that their display is handled through the
trix.display() methond, making those with extensive debugging info
much easier to read.



#### tracebk classmethod

    @classmethod
    def tracebk(cls):

Used internally. Returns current exception's traceback as a list. It
can be used in any `except:` clause for tracking down the location of
hard-to-find bugs.



#### xdata classmethod

    @classmethod
    def xdata(cls, data=None, **k):

Package extensive exception data into a dict to be passed as an
additional argument to a new exception.


```python3
from trix import *
raise TypeError("Bummer!", xdata(message='Testing!'))
```

    >>> from trix import *
    >>> raise TypeError("Bummer!", xdata(message='Testing!'))
    <class 'TypeError'>
    [
      "Bummer!",
      {
        "detail": {
          "message": "Testing!",
        }
      }
    ]
    Traceback:
      File "<stdin>", line 1, in <module>
    >>>



#### Debug Mode

When AUTO_DEBUG is True, the `imp.reload` method is imported to trix
as `reload` and the default exception handler is redefined to display
exception data in a more readable JSON-Display format (which is kind
of important, since `trix` packs really a lot of data in exceptions).



### trix class

The `trix.trix` class provides general basic utility described here in 
four main areas:

 * object creation
 * thread and process control
 * often-needed general utility
 * debugging and error handling




#### object creation

The `trix` classmethods for creating objects - including modules, 
values, and class instances of all kinds - is easy to use once you 
understand the concepts.

The `trix` package may reside at the root of the current working
directory or inside another package - either way, it's object creation
methods will work. The object creation methods are:

 * module   - return an external module, eg. 'socket'
 * nmodule  - return an internal module, eg. 'fmt.JSON'
 * create   - return an external object, eg. 'socket.socket'
 * ncreate  - return an internal object, eg. 'fmt.JSON'
 * value    - return external values,    eg. 'socket.AF_INET'
 * nvalue   - return internal values,    eg. 'fmt.JSON'

Notice that the methods for creating modules, class instances, and 
values are each mirrored by a method of the same name but prefixed 
with an "n". The "n" denotes that the given path will be internal to
the trix library. All calls to create internal modules, values, and
methods are made using the n-prefixed version. Calls to external 
modules or builtin objects/functions are made using one of the above
methods that is *not* prefixed with an "n".

The n-prefix methods simply prefix a given class path string with the 
value returned by the `innerpath` classmethod, as is shown in the next
section.


##### `innerpath` classmethod

    @classmethod
    def innerpath(cls, innerPath=None):

This method prefixes `innerPath` with any containing packages.

It returns a dot-separated string, `innerPath`, prefixed with any 
packages that contain this module. If the optional `innerPath` is 
None, the path to (and including) this package is returned.


```python3
import trix
trix.innerpath("net.url")
trix.innerpath()
```

    >>>
    >>> import trix
    >>> trix.innerpath("net.url")
    'trix.net.url'
    >>> trix.innerpath()
    'trix'
    >>>




##### `module` classmethod

    @classmethod
    def module (cls, path):

Returns a module given a string path. Specified module may be external
to the package in which this class is defined.

The given path must be a dot-separated string, the elements of which
are package(s) starting with the root package, and a module.

```python3

import trix
s = trix.module("socket")
print (s)

```

    >>> import trix
    >>> s = trix.module("socket")
    >>> print (s)
    <module 'socket'>
    >>> 




##### `nmodule` classmethod

    @classmethod
    def nmodule (cls, innerPath):

Returns a module given `innerPath`. Specified module must be inside
this package. Again, the given path must be a dot-separated string, 
starting with a sub-package within this package, followed by the
module you intend to import.

```python3

import trix
m = trix.nmodule("net.url")
print (m)

```

    >>> 
    >>> import trix
    >>> m = trix.nmodule("net.url")
    >>> print (m)
    <module 'trix.net.url'>
    >>> 

    #
    # NOTE: This classmethod is a shortcut for the following:
    #
    m = trix.module(trix.innerpath("net.url"))




##### `create` classmethod

    @classmethod
    def create (cls, path):

Create and return an object specified by argument `path`. The 
dot-separated path must begin with the path to the desired module. 
It must be suffixed with a name of a class defined in the specified 
module. (Eg, 'package.subpackage.module.ClassName')

Any additional arguments and keyword args will be passed to the
class's constructor.

Use the `create` method to create objects defined in external modules,
particularly in cases where the need for such an object isn't always
guaranteed. This helps keeps memory use to a minimum.


```python3

import trix
trix.create('trix.fs.Path')
trix.create('str', "Hello, World!")

```

    >>> trix.create('trix.fs.Path')
    <class 'trix.fs.Path'>
    >>> trix.create('str', "Hello, World!")
    'Hello, World!'



##### ncreate classmethod

    @classmethod
    def ncreate(cls, innerPath, *a, **k):

Create and return an object specified by argument `innerPath`.
The dot-separated path must start with the path to the desired
module within this package (but NOT prefixed with the name of
this package). It must consist solely of the name of a class 
defined in the specified module. Eg, 'net.server.Server'.

Any additional arguments and keyword args will be passed to the
class's constructor.

The `ncreate()` method is used from within this package. For creation  
of objects external to this package, use the `create()` method.

```python3
import trix
m = trix.ncreate('util.mime.Mime', "test.txt")
m.mimetype
```

   
    >>> m = trix.ncreate('util.mime.Mime', "test.txt")
    >>> m.mimetype
    'text/plain'
    >>>



##### value classmethod

    @classmethod
    def value(cls, pathname, *a):

Returns a module, class, function, or value, as specified by the
string argument `pathname`. If an additional arg is appended, it
must name a class, method, function, or value defined within the 
object specified by preceeding portions of the `pathname` spec.

```python3
import trix

# to load a method from a class, specify the method name
b64encode = trix.value('trix.util.compenc.b64', 'encode')
b64encode(b"Hello, world!")

# load a class
b64 = trix.value('trix.util.compenc.b64')
b64.decode(b'SGVsbG8sIFdvcmxkIQ==')
```

    >>> b64encode = trix.value('trix.util.compenc.b64', 'encode')
    >>> b64encode(b"Hello, world!")
    b'SGVsbG8sIFdvcmxkIQ=='
    >>> 
    >>> b64 = trix.value('trix.util.compenc.b64')
    >>> b64.decode(b'SGVsbG8sIFdvcmxkIQ==')
    b'Hello, world!'
    >>> 



To retrieve values from modules, specify a module as the first 
argument and a variable as the second.

```python3
import trix
trix.value('socket', 'AF_INET')
```

    >>> trix.value('socket', 'AF_INET')
    <AddressFamily.AF_INET: 2>
    >>> 


If more than one object is specified, trix.value returns a tuple

```python3
import trix
trix.value('socket', "AF_INET", "SOCK_STREAM")
```

    >>> trix.value('socket', 'AF_INET')
    <AddressFamily.AF_INET: 2>
    >>> 
    >>> trix.value('socket', "AF_INET", "SOCK_STREAM")
    (<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_STREAM: 1>)
    >>>




##### nvalue classmethod

    @classmethod
    def value(cls, pathname, *a):

Like `value`, but pass the inner path instead of full path.

```python3
import trix
trix.nvalue("util.compenc.b64").encode(b"Hello, World!")
trix.nvalue("util.compenc.b64").decode(b'SGVsbG8sIFdvcmxkIQ==')
trix.nvalue("util.compenc.b64", "decode")(b'SGVsbG8sIFdvcmxkIQ==')
```

    >>> trix.nvalue("util.compenc.b64").encode(b"Hello, World!")
    b'SGVsbG8sIFdvcmxkIQ=='
    
    >>> trix.nvalue("util.compenc.b64").decode(b'SGVsbG8sIFdvcmxkIQ==')
    b'Hello, World!'



#### process/thread creation


##### start classmethod

    @classmethod
    def start (cls, x, *a, **k):

Start executable object `x` in a new thread, passing any given *args 
and **kwargs.

```python3
import trix
s = trix.ncreate('net.server.Server', port=9999)
trix.start(s.run)
s.running

# note that the default server handler echos whatever text is received
c = trix.ncreate('net.connect.Connect', 9999)
c.write('What did I say?')
c.read()
```

    >>> s = trix.ncreate('net.server.Server')
    >>> trix.start(s.run, port=9999)
    >>> s.running
    True
    >>>
    >>> c = trix.ncreate('net.connect.Connect', 9999)
    >>> c.write('What did I say?')
    >>> c.read()
    'What did I say?'
    >>>



##### popen classmethod

    @classmethod
    def popen (cls, *a, **k):

Open a subprocess and return a Popen object created with the given
args and kwargs. This functions exactly as would creating a Popen
class directly, except that stdout and stderr are enabled by default.

The return value is a Popen object. Use its communicate() method
to read results of the command.


```python3
import trix
p = trix.popen("ps")
print (p.communicate()[0].decode(trix.DEF_ENCODE))
```

    >>> p = trix.popen("ps")
    >>> print (p.communicate()[0].decode(trix.DEF_ENCODE))
      PID TTY          TIME CMD
    10766 pts/0    00:00:00 bash
    13723 pts/0    00:00:00 python3



##### process classmethod

    @classmethod
    def process (cls, path, *a, **k):

Create a new `Process` object and use it to open, communicate with, 
and control a remote process. The `Process` class is quite specialized
to run certain objects from the `trix` package as remote applications
and so are typically created using the `trix.nprocess` method. It is,
however, quite flexible and will open, control, and communicate with
objects of any class that meet its requirements.

1. The first requirement is that the remote process must either begin
   looping on creation or must have some public method that loops 
   until the process is finished.
2. The second requirement is a bit more flexible: The `Process` class
   sends an integer as keyword argument "cport" specifying a socket
   port through which the remote process may connect to communicate.
   Though it may be ignored, there is no way for the `Process` object
   to query or control the remote process unless the object running in
   the remote process makes this connection and respond to commands 
   and queries.

Remember that the `trix.process` classmethod must be given the full
class path to objects that would run remotely. From the directory that
contains the trix package, the following example should work:


```python3
import trix
p = trix.process('trix.net.server.Server', 9999).launch('run')

# note that the default server handler echos whatever text is received
c = trix.ncreate('net.connect.Connect', 9999)
c.write('What did I say?')
c.read()

# a nice view of the remote object's status
p.rdisplay()

p.stop()
```



##### nprocess classmethod

    @classmethod
    def nprocess (cls, path, *a, **k):

Like `process`, but pass the inner path instead of full path.


```python3
import trix
p = trix.nprocess('net.server.Server', 9999).launch('run')
p.writeline('ping')
p.writeline('status')

p.readline()
p.readline()

p.stop()
```






### general


##### path classmethod

    @classmethod
    def path(cls, *a, **k):

Return a new `fs.Path` object with given args and kwargs, providing 
access to nearly all the functionality of the `fs` package.

```python3
import trix
f = trix.path("test.txt", affirm='touch').wrapper()
t = f.read()
if not t:
  f.write('Let There Be Text!\n')

r = trix.path("test.txt").reader()
print(r.readline())
```

    >>> f = trix.path("test.txt", affirm='touch').wrapper()
    >>> t = f.read()
    >>> if not t:
    ...   f.write('Let There Be Text!\n')
    ... 
    >>> r = trix.path("test.txt").reader()
    >>> print(r.readline())
    b'Let There Be Text!\n'
    >>> 



##### kcopy classmethod

    @classmethod
    def kcopy(cls, obj, keys):

Creates a subset of dict keys in order to select only desired (or 
allowed) keyword args before passing to functions and methods. 
Argument `keys` may be passed as a space-separated string. If the
dict object contains spaces or non-string keys, pass `keys` as a list.

```python3
import trix
d = dict(bytestr=b"encode me!", encoding="utf-8", errors="strict")
print (trix.kcopy(d, "encoding errors"))
```

    >>> d = dict(bytestr=b"encode me!", encoding="utf-8", errors="strict")
    >>> print (trix.kcopy(d, "encoding errors"))
    {'errors': 'strict', 'encoding': 'utf-8'}


Many trix package methods accept keyword argements for more
than one function called within a method. This is a convenient way to 
retrieve a set of key/value pairs containing only the subset of values
expected by any given function within such a method.



##### kpop classmethod

    @classmethod
    def kpop(cls, obj, keys):

Remove and return a set of `keys` from given dict. Argument `keys`
may be passed as a space-separated string. If the dict object 
contains non-string keys, pass `keys` as a list. 

NOTE: The dict `obj` that you pass to this method is affected.
      Specified keys will be removed and returned in a separate
      dict.

```python3
import trix
d1 = dict(a=1,b=9,c=4,d='light',e='mc2')
de = trix.kpop(d1, 'd e') # pop the d and e keys
de
d1
```


    >>> d1 = dict(a=1,b=9,c=4,d='light',e='mc2')
    >>> de = trix.kpop(d1, 'd e') # pop the d and e keys
    >>> de
    {'e': 'mc2', 'd': 'light'}
    >>> d1
    {'b': 9, 'c': 4, 'a': 1}





### display/debug


##### display classmethod

    @classmethod
    def display(cls, data, **k):

Print json data in display format.

```python3
import trix
d = dict(how=2, display='data')
trix.display(d)

# try alternate formats 
trix.display(d, fmt="fmt.List", tsep=":")
```

    >>> import trix
    >>> d = dict(how=2, display='data')
    >>> trix.display(d)
    {
      "display": "data",
      "how": 2
    }
    >>> trix.display(d, fmt="fmt.List", tsep=":")
    how:      2     
    display:  "data"
    >>> 



#### debug classmethod
  
    @classmethod
    def debug(cls, debug=True, showtb=True, **k):

Enable or disable debugging and formatted traceback.

The trix.dev module defines a Debug class that, when activated, 
reformats exceptions such that their display is handled through the
trix.display() methond, making those with extensive debugging info
much easier to read.



#### tracebk classmethod

    @classmethod
    def tracebk(cls):

Used internally. Returns current exception's traceback as a list. It
can be used in any `except:` clause for tracking down the location of
hard-to-find bugs.



#### xdata classmethod

    @classmethod
    def xdata(cls, data=None, **k):

Package extensive exception data into a dict to be passed as an
additional argument to a new exception.


```python3
from trix import *
raise TypeError("Bummer!", xdata(message='Testing!'))
```

    >>> from trix import *
    >>> raise TypeError("Bummer!", xdata(message='Testing!'))
    <class 'TypeError'>
    [
      "Bummer!",
      {
        "detail": {
          "message": "Testing!",
        }
      }
    ]
    Traceback:
      File "<stdin>", line 1, in <module>
    >>>


