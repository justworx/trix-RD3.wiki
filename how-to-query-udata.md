
# Querying Unicode Data

The udata.query feature can be of great help in understanding and 
using the unicode database to its full potential. The `udata.query()` 
classmethod accepts keyword arguments that let you specify the 
information you need and the codepoints you need it from, and displays
results in a tabular format.

 * Use the optional 'select' keyword argument to specify the properties to display for each selected codepoint. If not specified, a small set of defaults is used that shows a general overview of each selected codepoint
 * Use the 'blocks' keyword argument to pass a list (a python list object) of desired blocks to query. If not specified, all characters from all blocks are selected.
 * Use the 'where' keyword argument to specify an executable object (such as a function or lambda) that returns True only for codepoints you want to select. The executable object must accept one argument, a `udata.charinfo` object.

Call the udata.query() method in the python interpreter.

```python3
from trix.data.udata import *
udata.query(blocks=['Basic Latin', "Gothic"], where=lambda ci: ci.num != None)

```

This example selects codepoints with a numeric value from the "Basic Latin" and "Gothic" blocks.

    >>> from trix.data.udata import *
    >>> udata.query(blocks=['Basic Latin', "Gothic"], where=lambda ci: ci.num != None)
    
    BLOCK        ORD      CHAR  BIDI  BRACKET  CAT  NUM    NAME                      
    Basic Latin  0x30     '0'   EN    None     Nd   0.0    DIGIT ZERO                
    Basic Latin  0x31     '1'   EN    None     Nd   1.0    DIGIT ONE                 
    Basic Latin  0x32     '2'   EN    None     Nd   2.0    DIGIT TWO                 
    Basic Latin  0x33     '3'   EN    None     Nd   3.0    DIGIT THREE               
    Basic Latin  0x34     '4'   EN    None     Nd   4.0    DIGIT FOUR                
    Basic Latin  0x35     '5'   EN    None     Nd   5.0    DIGIT FIVE                
    Basic Latin  0x36     '6'   EN    None     Nd   6.0    DIGIT SIX                 
    Basic Latin  0x37     '7'   EN    None     Nd   7.0    DIGIT SEVEN               
    Basic Latin  0x38     '8'   EN    None     Nd   8.0    DIGIT EIGHT               
    Basic Latin  0x39     '9'   EN    None     Nd   9.0    DIGIT NINE                
    Gothic       0x10341  '𐍁'   L     None     Nl   90.0   GOTHIC LETTER NINETY      
    Gothic       0x1034A  '𐍊'   L     None     Nl   900.0  GOTHIC LETTER NINE HUNDRED
    qtime: 0.176986


Notice that the first line of the printed results presents column 
titles in all capital letters (to make distinction easier. This is 
the default set of result titles, used because no "select" keyword 
argument was given to the `udata.query()` method.

The full list of available column titles is:

    'char', 'c', 'block', 'bidi', 'bidirectional', 'bracket', 'cat',
    'category', 'num', 'numeric', 'dec', 'decimal', 'dig', 'digit',
    'name', 'props', 'properties', 'bidiname', 'catname', 'ord'

Several of these are aliases (a space-saving measure for lambdas):

 * bidi = bidirectional
 * cat  = category
 * char = c
 * dec  = decimal
 * dig  = digit
 * num  = numeric
 * props = properties


    More query examples will be given below, as time permits, but 
    first, an explaination of the `charinfo` class is in order.


### charinfo


The `udata.charinfo` class is a text iterator that provides extended 
information for current unicode character. It's used internally by the
`data.scan` and `udata.query()` objects.

A `charinfo` object can be created by passing text, an iterator, or
a generator to the `charinfo()` constructor, but the common use for
charinfo objects is as the argument to callback methods.

The `udata.query` keyword argument "where" expects a callback method 
or lambda that receives a charinfo object. The method should then use 
the charinfo object to determine whether the current character is to 
be selected for the final results. In such cases, you must use the 
charinfo object's properties to determine whether to select.

    udata.query(where=lambda ci: ci.PROPERTY = SELECTION_CRITERIA)

The udata.query method calls the "where" lambda once for each 
codepoint in the query. Only those codepoints for which the callback 
lambda (or function, or method) returns True will be selected and
displayed.


```python3
from trix.data.udata import *
udata.query(where=lambda ci: ci.cat=='Pc')

```

##### charinfo properties

Because `charinfo` is an iterator, a large number of informational
properties can be supported with very low memory overhead.

*From python's `unicodedata` module*

 * name            : Return unicodedata.name.
 * decimal         : Return unicodedata.decimal.
 * digit           : Return unicodedata.digit.
 * numeric         : Return unicodedata.numeric.
 * category        : Return unicodedata.category.
 * bidirectional   : Return unicodedata.bidirectional.
 * combining       : Return unicodedata.combining.
 * east_asian_width: Return unicodedata.east_asian_width.
 * mirrored        : Return unicodedata.mirrored.
 * decomposition   : Return unicodedata.decomposition.


*From the trix `data.udata` package*

 * block     : Return the name of the block containing this character.
 * bracket   : Return bracket data.
 * properties: Return properties associated with this character.
 * ord       : Ordinal string.


*ALIASES - for use in scanquery and in lambdas where space is tight*
 * bidi : Alias for unicodedata.bidirectional.
 * cat  : Alias for unicodedata.category.
 * num  : Alias for unicodedata.numeric.
 * dec  : Alias for unicodedata.decimal.
 * dig  : Alias for unicodedata.digit.
 * props: Alias for udata.properties.
 * lend : Alias for self.lineend.


*USED INTERNALLY*
    - Properties in this section are not selectable in udata.query,
      but exist for use by trix classes (Eg., Scanner) and certainly
      may be useful in query "where" lambdas.

 * quote    : True if character has the property 'Quotation_Mark'
 * space    : True if the current codepoint is 'White_Space'.
 * ss       : -1 if subscript; 1 if superscript; zero if neither;
 * sub      : True if subscript.
 * sup      : True if superscript.
 * alpha    : True for letters.
 * alphanum : True for digits and letters.
 * connector: True for 'underscore' (LOW LINE, TIE) connectors.
 * lineend  : True if line-ending character (CR, LF, 0x85).
	
	
*DISPLAY FEATURES*
    - These are not intended for use in program code, but they can be 
      useful for informational purposes; use them to lookup the 
      meaning of bidi codes, property aliases, etc...

 * bidiname: Full name expanded from `self.bidirectional` code.
 * catname : Full name expanded from `self.category` code.
 * info    : Return a dict with all attributes of the current character.


#### Query Examples

    --- coming soon ---

