# Delimited Streams

**NB** Delimited Streams are internal to the library. You don't need to understand them in order to use the library.

The `DelimitedStream` class is a read only stream that reads up to, but not including, a delimiter and stops. It is always a wrapper around an existing stream, normally a network stream, and handles its own buffering internally.

The delimiter is the first line read by the stream, which is not returned by it, and data is then returned until a line starting with the delimiter is reached. It does not return the terminating delimiter, but reads the wrapped stream to the end of the line.

For example, if the data in the wrapped stream is

    ----------------------abcde
    xyz
    123456789
    ----------------------abcde

the delimited stream would return the lines "xyz" and "123456789". Note that there would not be any EOL (`lf` or `crlf`) termination on the last line, as the delimiter is a line on its own, and the data does not include the EOL before it.

The delimiter lines should include a GUID, or something similarly unique, to reduce the probability that the data includes the delimiter to an infinitesimal value.

A `DelimitedStream` can cope with either `crlf` or `lf` line termination.

The stream has a `ReadLine()` method that allows it to be used as a text stream, but also `Read()` and `ReadByte()` methods that allow it to be used for binary data. It is possible to read several lines as text from the start of the stream, then switch to reading binary.

The terminating delimiter can have data on the line after the delimiter itself, which will be ignored.

## Nesting Delimited Streams 

Delimited Streams can be nested, so that one outer delimited stream can have several other delimited streams within it (one at a time). For example:

	---------------Outer
	---------------Inner1
	Inner1 data
	---------------Inner1
	---------------Inner2
	Inner2 data
	---------------Inner2
	---------------Outer

An outer delimited stream is created first:

    DelimitedStream outer = new DelimitedStream(networkStream);

This will read down to the Outer terminator. Then an inner delimited stream is created to read the first data set:

    DelimitedStream inner = new DelimitedStream(outer);

When the end of stream is reached on `inner`, there is a problem, because it will have internally read and buffered up to 8K of data from `outer`, so `outer` is no longer able to return the data for the second data set.

To cope with this, the `DelimitedStream` class also has `GetOverrun()` and `PushbackOverrun()` methods. These allow `inner` to pass the excess data that it has read back to `outer` before the next inner stream is created. For example:

	outer.PushbackOverrun(inner.GetOverrun());

This must be done when `inner` is Disposed of and, obviously, before the next inner stream is created. `outer` will first send data from this overrun data before any other data from the stream it is wrapping. If there were several more inner streams to be read, overrun data might be pushed back several times, so `PushbackOverrun()` ensures that data is pushed to the start of the buffer it uses for this.

This pushback mechanism is handled automatically when one `DelimitedStream` is nested within another (the `Dispose` method checks whether the wrapped stream is a `DelimitedStream` and pushes back automatically if it is). The methods are public so the `DelimitedStream` can be used as part of another stream mechanism (in the library it is a wrapper around the network stream, so these methods are used to allow the next "packet's" data to be pushed back). Calling them explicitly when the objects are handling it automatically is not a problem, just a waste of time.

## async operation

The `CopyToAsync` method is currently disabled (throws a `NotImplementedException`) because the `DelimitedStream` is not currently thread safe, and `CopyToAsynch` would be capable of causing threading errors.