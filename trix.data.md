
# trix.data

The `trix.data` package provides several tools for data extraction, 
storage, and analysis.

 * extraction - `cursor`, `scan`
 * storage    - `database`
 * analysis   - `param`

The `cursor.Cursor` class is great for reading data, typically 
"line-by-line", but it can work with nearly any data type.

The `scan` package is under construction and currently has only a few
features, but it's already useful for quickly accessing extended 
unicode character properties with very little overhead.

Though a bit complicated at first sight, the `database` module is 
actually easy to master. It allows data storage and access using any
DB-API-2 dbms.

The `param.Param` class defines a set of abbreviated methods for use
in tight spaces such as lambdas that select and/or massage data for
`Cursor` and `pdq.Query` objects.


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
of character qualities.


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


#### The `scan` Package

The `data.scan` package defines two classes that may be useful for
examining text. The `charinfo` class is an iterator that provides
information on the various properties and attributes of unicode
characters. The `Scanner` class provides a useful interface for 
working with strings of unicode text.

The `Scanner.cc` property loads the next character from the data
being scanned, and `Scanner.c` holds the current character - the
character last loaded by calling `Scanner.cc`.

The `Scanner.scanto()` method collects characters (escaping those 
prefixed with the escape character, a single backslash character
defined as `Scanner.Escape`). A string is returned, starting with
the next character and ending at the character before the next
occurrance of the argument character given to `scanto()`.


```python3
from trix.data.scan import Scanner
s = Scanner("Abcdefg!\n")

print(s.cc)
print(s.c)

print(s.scanto('d'))

```


###### Using ScanQuery

The scan.scanquery module lets you query the unicode database for
characters that match some selection criteria.

The `scanquery.query()` function is intended to help us find the 
information we need to build efficient scanning methods.

The idea is to select character info (eg., category, props, etc...) 
matching keyword argument specifications.

KWARGS:
 * select : A list of `charinfo` properties to select.
            Eg, select="char numeric decimal digit" 
 * blocks : A list of blocks to query. 
            Eg, blocks=['Basic Latin', 'Gothic']
 * where  : A callable object that returns True for objects that 
            should be selected, else False.
            Eg, where=lambda c: c.numeric != None
 
 * text   : The `text` kwarg may be specified instead of 'blocks'
            to query info from a given string (or other iterable).
            Eg, text="Text I'm having trouble parsing!" 

Either `blocks` or `text` may be specified, not both. If neither is
specified, all characters from all blocks are checked for matches.

```python3
from trix.data.scan.scanquery import *
query(
    select="block char numeric decimal digit",
    blocks=['Basic Latin', 'Gothic'],
    where =lambda c: c.num != None 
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
 - cat = category
 - char = c
 - dec = decimal
 - dig = digit
 - num = numeric
 - props = properties

The "ord" value is thrown in to the scanner; it doesn't have a 
corresponding method in `charinfo`. (Maybe I should add that.)


NOTE:
Looking up "properties" is now quite a bit faster. It takes my
poor old computer 4-5 seconds to get through all the codepoints.

```python3

from trix.data.scan.scanquery import *
query(select = "block ord bidi cat props")

```

If you have a specific set of characters you want to learn more about,
use the 'text' keyword instead of 'blocks'.

```python3
from trix.data.scan.scanquery import *
query(
  text="/\\|", 
  select="char bidi bidiname cat catname name props"
)
```

This one looks for pattern syntax with bidi and cat like "/". Because
neither blocks nor text is specified, it searches all characters.

```python3
from trix.data.scan.scanquery import *
query(
  select="block char bidi cat name props",
  where=lambda c: (c.bidi=='CS') and (c.cat=='Po')
)

```

Look for every "SOLIDUS". Note that not all codepoints have a value
for 'name', so we need to check that name exists.

```python3
from trix.data.scan.scanquery import *
query(
  select="block ord char name props",
  where=lambda c: c.name and ("SOLIDUS" in c.name)
)

```


