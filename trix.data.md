
# trix.data

The `trix.data` package provides several tools for data extraction, 
storage, and analysis.

 * extraction - `cursor`, `scan`
 * storage    - `database`
 * analysis   - `param`, `udata`

The `cursor.Cursor` class is great for reading data, typically 
"line-by-line", but it can work with nearly any data type.

The `param.Param` class defines a set of abbreviated methods for use
in tight spaces such as lambdas that select and/or massage data for
`Cursor` and `pdq.Query` objects.

The `scan` package is under construction and currently has only a few
features, but it's already useful for quickly accessing extended 
unicode character properties with very little overhead.

Though a bit complicated at first sight, the `database` module is 
actually easy to master. It allows data storage and access using any
DB-API-2 dbms.

The `udata` module provides access to additional unicode data that's
not provided by python's `unicodedata` module.


#### Chain, Param, and, Cursor

The `Cursor` objects' main task is to step through python data 
analyzing and selecting those items that are useful to some task
at hand. Such selection and manipulation is handled by callback 
functions. A `Param` object containing the current value `v` and key
or index `i` is passed as the argument to these callback functions.

The `Param` class methods come in two layers - those that return
`self` and those that return other calculated values. Param's base
class, `Chain`, handles the former. 


###### Chain

The `Chain` constructor accepts only one argument - a value to be held
(and manipulated by object methods). Param's constructor accepts two 
arguments - a value to hold (which is passed on to Chain) and the
identifier of the value (usually a dict key or integer offset into
the data being held).

The `Chain` methods always return `self`, so calls may be "chained" 
together.

```python3
from trix.data.param import *
c = Chain("This should be a list of words.")
c.split().call(c.v.insert, 2, 'NOT').join().v

```


###### Param

The `Param` methods return calculated values rather than setting 
`self.v`. Param objects include a __getitem__ method which may be used 
when their values are dict-like or list-like, as well as comparison 
and constants (true and false), evaluation methods such as `len()`,
a list merging `merge` method that handles either append or insert
(as is appropriate to the given args), and a `fn` method that executes
the given callable and returns the result.

```python
from trix.data.param import *
p = Param([[1,2,3],[4,5,6]])
p.merge([[7,8,9],[10,11,12]])
p.merge(["Lucky Thirteen!"])

p.len()

```


###### Cursor

Cursor is a fast and easy way to iterate over data of most any kind.

```python3
from trix.data.cursor import *
c = Cursor(dict(a=1,b=9,c=4))
c.fetch()

# To manipulate data before yeilding, include a `use` callback.
# The callback argument `p` is a Param object.
c = Cursor([['1','2'], ['3','4']], use=lambda p: p.join())
print (c.fetch())
c.fetch()

```


#### The `database` Module

The `database.Database` class wraps DB-API 2.0 database access.

Pass the constructor a config dict and/or kwargs with keys:
 - module: a db-api-2 module or module name (default: "sqlite3")
 - args  : arguments to be passed to the open() method.
 - path  : file path to the db file (if applicable); if included,
           this value is prepended to args.
 - setup : A conf file containing 'create' and 'op' query dicts.
 - auto  : Bool; auto-init blank database if True.
 
 Alternately, `config` may be a file-based database's path with
 optional kwargs specifying the other params.


```python3
from trix.data.database import *
db = Database("test.sqlite3")
db.open()
db.execute('create table Test (a,b,c)')
db.execute('insert into Test values (1, 2, 3)')
db.execute('insert into Test values ("a","b","c")')

c = db.execute("select * from Test")
c.fetchone()
c.fetchall()

```


#### The `udata` Package

The `data.udata` package defines a `udata` class with classmethods
that provide access to extended data from the Unicode Database. This
extra data is used by other packages to provide expanded understanding
of unicode data.


```python3
from trix.data.udata import *

# block names
all_block_names = udata.blocknames()
all_block_names[0]

# dict with blocknames : range values
block_info_dict = udata.blocks()
block_info_dict[all_block_names[0]]

# the name of the block a character belongs to
udata.block('c')

# bracket information
udata.bracket("[")

# properties of a character
udata.properties("c")

```


###### udata.query


The `udata.query()` method lets you query the unicode database for
codepoints that match selection criteria. It's intended to help us 
find the information we need to build efficient scanning methods.

The idea is to select character info (eg., category, props, etc...) 
matching keyword argument specifications.

KWARGS:
 * select : A list of `charinfo` properties to select for display.
            Eg, select="char numeric decimal digit properties" 
 * blocks : A list of blocks to query. 
            Eg, blocks=['Basic Latin', 'Gothic']
 * where  : A callable object that receives a `charinfo` object and
            returns `True` for objects that should be selected.
            Eg, where=lambda ci: ci.numeric != None
 
 * text   : The `text` kwarg may be specified instead of 'blocks'
            to query info from a given string (or other iterable).
            Eg, text="I'm having trouble parsing this text!" 

Either `blocks` or `text` may be specified, not both. If neither is
specified, all characters from all blocks are checked for matches.

```python3
from trix.data.data.udata import *
query(
    select="block char numeric decimal digit",
    blocks=['Basic Latin', 'Gothic'],
    where =lambda ci: ci.num != None 
  )

```

The complete list of property names is:

    [
      'char', 'c', 'block', 'bidi', 'bidirectional', 'bracket', 'cat', 
      'category', 'num', 'numeric', 'dec', 'decimal', 'dig', 'digit',
      'name', 'props', 'properties','bidiname','catname', 'ord'
    ]

Several of these are aliases (a space-saving measure for lambdas):
 - bidi = bidirectional
 - cat  = category
 - char = c
 - dec  = decimal
 - dig  = digit
 - num  = numeric
 - props = properties

NOTE:
Looking up "properties" is relatively slow, so it should be the last
specified if there are more than one selection criteria in a 'where'
callable. For example, if you're looking for characters with the
"White_Space" property, you might check for a bidi value of "WS" 
before checking that "White_Space" is in the properties list.

```python3

from trix.data.udata import *
udata.query(
	select='ord char bidi bidiname cat catname props',
	where=lambda ci: ci.bidi=='WS' and 'White_Space' in ci.props
)

```

If you have a specific set of characters you want to learn more about,
use the 'text' keyword instead of 'blocks'.

```python3
from trix.data.data.udata import *
query(
  text="/\\|", 
  select="char bidi bidiname cat catname name props"
)
```

This one looks for pattern syntax with bidi and cat like "/". Because
neither blocks nor text is specified, it searches all characters.

```python3
from trix.data.data.udata import *
query(
  select="block char bidi cat name props",
  where=lambda c: (c.bidi=='CS') and (c.cat=='Po')
)

```

Look for every "SOLIDUS". Note that not all codepoints have a value
for 'name', so we need to check that name exists.

```python3
from trix.data.data.udata import *
query(
  select="block ord char name props",
  where=lambda c: c.name and ("SOLIDUS" in c.name)
)

```




#### The `scan` Package

The `data.scan` package defines the `Scanner` class, which provides a 
useful interface for working with strings of unicode text.


```python3
from trix.data.scan import Scanner
s = Scanner("Abcdefg!\n")

print(s.c)
print(s.cc)

print(s.scanto('f'))

```


#### `Scanner`

The `Scanner` class scans unicode text. Its features may be helpful
when parsing text.

To create a Scanner, pass an iterable that generates codepoints.

```python3
from trix.data.scan.x_scan import *
s = Scanner("csv, 'foo, ok?', bar")

```


###### properties

The `Scanner` class provides two properties for accessing codepoints
from the input iterator.
 
 1. The `cc` property returns a charinfo object loaded with the next
    codepoint from the iterable text given to the constructor.
 
 2. The `c` property, returns a charinfo object loaded with the 
    current codepoint. However, if `next` has not yet been called
    - that is, if the current codepoint is `None` - then `c` will 
    call it automatically and return the first codepoint. Subsequent 
    calls to `c` return the current codepoint.

These methods may be called in any order.


###### charinfo

The `c` and `cc` properties returns a `charinfo` object, which  
providess a set of informative properties related to the codepoint it
currently holds.

Read the `charinfo` help for details.

```python3
from trix.data.scan.x_scan import *
help(charinfo)

```

###### scanning codepoints

The `charinfo` class provides the property `c`, which returns the 
current codepoint.

```python3
from trix.data.scan.x_scan import *
s = Scanner("Abc 123\n")

s.c.c  # returns 'A', the first codepoint 
s.c.c  # keeps returning 'A' until the iterator advances
s.cc.c # moves forward by one codepoint and return the new value
s.c.c  # returns the current codepoint until the iterator advances

```


###### callback selection

The root of the `Scanner` class functionality is in methods that rely
on callback functions to scan through codepoints.


###### ignore

The `ignore` method passes all characters that match the criteria
specified by a given callback executable. It stops on the codepoint
following the last match.

```python3
from trix.data.scan.x_scan import *
s = Scanner("Abc 123\n")
s.ignore(lambda ci: ci.c in "Abc")

# s.ignore stops on the next character that does NOT match the
# callback function's criteria, so use 's.c' to access the charinfo.
s.cc.c
s.cc.c

```


###### collect

The `collect` method collects all characters that match the criteria
specified by a given callback executable. It stops on the codepoint
following the last match.

```python3
from trix.data.scan.x_scan import *
s = Scanner("Abc 123\n")
s.collect(lambda ci: ci.cat in ['Ll', 'Lu', 'Nd'])
s.ignore(lambda ci: ci.cat == 'Zs')
s.collect(lambda ci: ci.cat in ['Ll', 'Lu', 'Nd'])

```



