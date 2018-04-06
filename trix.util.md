

# trix.util

The `trix.util` package contains a variety of modules and packages
that don't necessarily fit specifically in any one of the other trix
packages. Some are extremely short, and a few containing nothing but
import statements. Several are complicated, extensive, and contain a 
fair number of submodules. Some are interdependent, while others don't
import any other code at all. There's little that ties them together
in conceptual terms, so they're categorized as 'utilities'.



## trix.util.bom

The bom module is an example of a simple util module. It contains one
function: `testbom()`. It can currently detect the byte order mark of
bytes encoded in "utf_32", "utf_16", and "utf_8_sig" encodings.

```python3
from trix.util import bom
b32 = "Abcdefg!".encode('utf_32_le')
bom.testbom(b32)
```

    >>> b32 = "Abcdefg!".encode('utf_32_le')
    >>> bom.testbom(b32)
    'utf_32_le'
    >>> 



## trix.util.cache

The `Cache` class provides short-term storage of values that may be
needed repeatedly but are expensive to calculate. It was created for
property-list storage in the `data.udata.properties()` function, but
may prove useful in other areas.

```python3
from trix.util.cache import *
c = Cache(timeout=60, maxsize=10)
c.set('foo', 'bar')
c.get('foo')
```

    >>> from trix.util.cache import *
    >>> c = Cache(timeout=60, maxsize=128)
    >>> c.set('foo', 'bar')
    >>> c.get('foo')
    'bar'

The Cache object will clean itself up, removing items that time
out or that have been around longest once `maxsize` is reached. 
Cleanup occurs after each call to `get` or `set`.



## trix.util.compenc

The compenc module provides classes for encoding bytes to base16, 
base32, base64; for zlib and bz2 compression; for "compacting"
and "expanding" bytes - a combination of zlib-compression and base64
encoding. Note that `compacting` bytes is not necessarily to make a
base64 string smaller, but to make it as small as possible while 
keeping it the data it contains portable (in base64 format).

Defined classes are `b64`, `b32`, `b16`, `hex` (binhex), `zlib`, and
`bz2`. Each contains an `encode` and a `decode` method. The `b64`
class also contains `sencode` and `sdecode` for standard base64 and
`uencode` and `udecode` methods for url-safe base64.

Compacting and Expanding are done with functions `compact` and 
`expand`.

```python3
from trix.util.compenc import *
b = b64.encode(b"Hello, World!")
print (b, '=', b64.decode(b))

b = compact(b'{"json": "is fun to compact"}')
print (b, '=', expand(b))

```



## trix.util.enchelp

The `EncodingHelper` class is base to many `trix` package classes. It
is intended mostly for internal use, implementing commonly-needed
encoding-related tasks. See the python help for more information.



## trix.util.encoded

The `Encoded` class holds byte data. It's main purpose is to search
the bytes it holds looking for an charset or encoding specifier. It
also checks for BOM (calling the `trix.util.bom` module) and provides
a `reader()` method for streaming the bytes.



## trix.util.jenc

Defines the `JSONDisplay` class, used to convert objects in python
structures (eg., `dict`, `list`, etc...) to a string representation 
when being parsed to a JSON string.



## trix.util.lineq

The `LineQueue` class is used by sockets to collect stream data and
queue it into lines that may be accessed safely after being completely
read to their trailing CR/LF ending.



## trix.util.loglet

The `Loglet` class logs any given data object to a file in display
JSON format. It's primary purpose is for debugging the trix library.
It is especially useful when debugging across processes, as it does,
by default, create a new file for each process - each appended with
the process-id.

The loglet can be accessed throughout the package by using the 
`trix.log()` method. Simply pass `trix.log()` any data you want to
track.



## trix.util.mime

The `Mime` class is used by Path (and, so, by all `fs` module classes)
to determine the type of file wrapper to use when opening a file with
the `reader()` or `wrapper()` methods.

```python3
from trix.util.mime import *
m = Mime('test.txt')
m.guess

```

    >>> from trix.util.mime import *
    >>> m = Mime('test.txt')
    >>> m.guess
    ('text/', None)



## trix.util.network

The `Host` class provides a variety of useful, or at least interesting,
information realted to the network connection of the computer on which
python is running. Use the `Host.display()` method for a visual.

`Host` also provides a rudimentary `portscan()` method that can be 
used to make sure servers and remote processes exited cleanly. (Note:
it runs a bit slowly, and this probably won't change since it's main
purpose is debugging.)

```python3
from trix.util.network import *
h = Host()
h.display()
h.portscan()

```



## trix.util.open

The `Opener` module is used internally to select the best file opening
method for the currently-running python version. The fs.file module
uses it for opening files.



## trix.util.process

This module defines the `Process` class, which is created by the
`trix.process()` classmethod, described in the `trix.md` doc file.



## trix.util.runner

The `Runner` class is the base for all classes that need to operate
on a loop, either threaded, in a remote process, or in the main thread.
It implements the connection to the main thread when running in a
remote process, and supplies the basic, rudimentary responses to 
queries from the controlling process.

Whenever you see a `start` method in an instance object, you can bet 
the object is based on `Runner`. Check its `display` property for a
printed description of its status.



## urlinfo

The `urlinfo` class parses a given `url` string.



## validate

The `checkrange` class can be used to check that values are within
the correct range (as provided to the constructor).



## xcsv

Imports the csv library.



## xjson

Imports python's `json` library and defines the `JSONDisplay` class,
a JSONEncoder that handles any unparsable type (during conversion of
an object to json text) by returning the unparsable object's repr()
value.



## xqueue

Imports the correct version of the python module that defines Queue.







