

#### Buffer

The Buffer class, defined in trix.util.stream.buffer, is based on 
Stream, but contains a temp file that provides its own stream. Write 
data to Buffer using the Buffer.write() method or a `Writer` 
returned by the Buffer.writer() method.

After using writing methods to fill the buffer, use `seek(0)` to
return to the start of the buffer data, then use Buffer.read() or the
reading methods of the Reader class to retreive the buffered data.

    NOTE: Don't forget to use `seek` to return to the beginning of
          the buffer if you're using a `Reader` to retrieve buffered
          data!

Buffer accepts either byte or unicode strings, but it is important to
understand the parameters required for the input and output you need
before creating a Buffer object.


###### Buffer with Unicode

The default behavior of Buffers is to accept and return unicode text.

```python
from trix.util.stream.buffer import *
b = Buffer()
b.write(u"Hello, world!\n")
print (b.read())

```

Buffer objects internally store all data as UTF8-encoded bytes which
are, by default, decoded to unicode before they're returned. It is 
possible, however, to recode the bytes by passing an encoding to the 
read method or to the Reader constructor.

```python
from trix.util.stream.buffer import *
b = Buffer()
b.write(u"Test!\n")

from trix.util import enclist
results = [["ENCODING:", "BYTES:"]]
for enc in enclist.ENCODINGS:
  results.append([enc, b.read(encoding=enc)])

from trix.fmt import Grid
Grid().output(results)

```


###### Buffer with Bytes

To work with byte strings, pass the Buffer constructor the encoding 
in which bytes should be expected by writing methods and returned by 
reading methods.

```python
from trix.util.stream.buffer import *
b = Buffer(encoding='cp037')

cp037bytes = u"Hello, World!\n".encode(encoding='cp037')
b.write(cp037bytes)
b.read()

```

By default, reading from a Buffer with an encoding specified returns
encoded bytes. However, you can force the object to return a unicode
string by passing encoding=None explicitly to the read() method or
the to the various reading methods of a Reader object.


```python
from trix.util.stream.buffer import *
b = Buffer(encoding='cp037')

cp037bytes = u"Hello, World!\n".encode(encoding='cp037')
b.write(cp037bytes)
b.read(encoding=None)

```


###### Buffer Streams

The `Buffer` class defines `writer()` and `reader()` methods that 
return `Writer` and `Reader` objects, respectively. These 
classes opperate in a way very similar to the `stream.Writer` and
`stream.Reader` classes, but with some important differences.

Where `Reader` and `Writer` use the mode and encoding of the file 
they're streaming to read and write correctly, the `Reader` and
`Writer` uses (only) encoding to facilitate entry and withdrawl
of buffer data. This leaves room for more flexibility. With Reader, 
you get what *is*. With a buffer, you can get what you need.

With a buffer, obviously, writing must come first - either by passing 
data to `Buffer.write()` or by creating a `Writer` (usually by 
calling the `Buffer.writer` method) and writing data incrementally.

```python3
data = ["Hello!\n", "How are you?\n"]

from trix.util.stream.buffer import *
b = Buffer(encoding='utf_8')
w = b.writer(mode="w")
w.writelines(lines)
w.write("I'm doing fine, myself.")
```

When you're ready to read, don't forget to seek to the beginning of
the file (or to wherever you want to start). The standard `Reader`
methods are available in `Reader`, as well as some additional
methods for reading bytes or unicode specifically.

Note that, unlike the Buffer class, none of the Reader methods
accept kwargs, so you can't pass an encoding to any of them.

```python
from trix.util.stream.buffer import *
b = Buffer(encoding='utf_8')
b.write("Hello!\nHow are you?\nI am fine.\n")

r = b.reader(mode='r')
r.seek(0)

r.readline()
r.readline()
r.read(5)
r.read()
```


