Welcome to the lab-04 wiki!

Buffers are a class in JavaScript that enable developers to read and interact with streams of binary data.

An instance of the Buffer class is an allocation of memory represented as an array of integers.  Once instantiated, we can decode this array and manipulate it, save it as a new file, etc.

Prior to nodeJs 8.0, new Buffers could be instantiated by simply calling a `new Buffer()`; however, any memory allocated by the buffer but not overwritten has the potential to contain previously written data, which may be sensitive.  New versions of node require Buffers to be instantiated with `Buffer.from()`.
