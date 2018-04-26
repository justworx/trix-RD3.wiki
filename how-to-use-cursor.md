

# Cursor Overview

The `trix.data.cursor.Cursor` class provides a fast and easy way to 
iterate over data. The `Cursor` object creates a generator for nearly
any kind of data object you pass it.

Use the `Cursor.fetch()` method to return items one at a time.

```python3
from trix.data.cursor import *

c = Cursor([['1','2'], ['3','4']]) # create a cursor object

c.fetch() # fetch items
c.fetch()

```

`Cursor` steps through the (two) items in this list, returning one 
each time you call `c.fetch()`. Since the items in the given list are
themselves lists, that's what is returned - two lists. When the list
is exhausted, StopIteration is raised.

    >>> 
    >>> from trix.data.cursor import *
    >>> 
    >>> c = Cursor([['1','2'], ['3','4']]) # create a cursor object
    >>> 
    >>> c.fetch() # fetch items
    ['1', '2']
    >>> c.fetch()
    ['3', '4']
    >>> 
    >>> c.fetch()
    <class 'StopIteration'>



###### Manipulating Fetched Data

To manipulate data before yeilding, pass a callback function, method,
or lambda via the "use" keyword argument.

The callback will receive argument `p`, a `Param` object from the
`trix.data.param` module. The callback may manipulate the `Param` 
object's value or leave it as-is. 

```python3
from trix.data.cursor import *
c = Cursor([['1','2'], ['3','4']], use=lambda p: p.join())
c.fetch()
c.fetch()

```

Callback return values must be something that evaluates to True, or 
the item will not be included in results. Since `Param.join` returns
self, both items are displayed.



###### Excluding Items

You can prevent an item from being processed by returning `None` (or
anything that evaluates to False) from the `use` callback. 

```python3
from trix.data.cursor import *
c=Cursor([[1,2],[3,4],[5,6]], use=lambda p: 3 not in p.v)
c.fetch()
c.fetch()

```
In this example, the middle item is ignored because it contains 3.

    >>> c=Cursor([[1,2],[3,4],[5,6]], use=lambda p: 3 not in p.v)
    >>> c.fetch()
    [1, 2]
    >>> c.fetch()
    [5, 6]



#### Use Cursor with File Input

By far, the most important use for `Cursor` is reading large files or
streams from network sources. This is much faster than loading large 
files into memory and then processing.

```python3
from trix.data.cursor import *
from trix.fs.file import *

f = File('trix-test.txt', encoding="utf_8") # create a file
f.write("Abc,Def,Ghi\nJkl,Mno,Pqr\n")

r = f.reader(mode="r") # read the file text
c = Cursor(r)
c.fetch()

r.seek(0) # start at the beginning and try again with a "use" clause
c = Cursor(r, use=lambda p: p.strip().split(','))
c.fetch()
c.fetch()

```



#### A Note on `Cursor.fetch`

The `Cursor.fetch` attribute is a property that returns a callable
object of type `Fetch`, which returns the value of the next item.

The `Fetch` object also has several value properties of its own, which
can be accessed without advancing the iteration.

```python3
from trix.fs.file import *
c = Cursor( dict(a=1,b=9,c=4) ) # iterate through a dict
c.fetch()   # fetch the first item
c.fetch.i   # get the item's key (it's a key because this is a dict)
c.fetch.v   # get the item value
c.fetch.iv  # get a tuple with (key, value)
c.fetch.vi  # get a tuple with (value, key)

c.fetch()   # continue with the next item...
c.fetch.vi  #
```





