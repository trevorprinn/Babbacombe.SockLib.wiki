# Messages format #

**NB** You don't need to understand the underlying format in order to use the library. 

Messages always contain a header of 2 lines of text (terminated by lf or crlf) in UTF-8 followed by data. The format of the data depends on the message type char.

The entire message packet is wrapped within 2 identical delimiter lines, randomly generated for each packet.

## Header ##

The first character is the message type char. This is one of

Char|Data format
----|------------
T|UTF-8 Text
S|Status Message
U|Unicode Text
X|XML document
B|Binary data
F|A list of filenames
M|Multipart data

Custom Message types can also be created, in which case the message type is any character other than these. 

The remainder of the first line is an optional session identifier. If generated and sent by the server, this may be included in subsequent requests sent by the client and responses from the server.

The second line is an application defined command or status. The client can optionally send a command to the server to help it interpret the meaning of the data. It may be left blank if the server doesn't need to change its behaviour based on the command (e.g. if a list of files is requested).

The server returns a status on the second line. If blank the request has been processed without problems. Otherwise the characters up to the first space should be interpreted as a status code, and the remainder (if any) as a status message.

For example:
```
T55
Log
No errors detected
```
might be a request sent from client 55 to log the message "No errors detected".

The reply might be:
```
S55

```
if the request was successful, or
```
S55
FULL Disk full
```
if the log file's disk is full.

If there is an unhandled exception the server sends back a status of "Exception", the status message is the exception message, and the data the full text of the exception.

## Text Data Formats ##

If the message type is T, S, U or X the data portion contains text in the specified format until the end of the data stream.

## Binary Data Format

If the message type is B the data portion contains binary data to be handled by the server or client. The action taken will probably depend on the command line.

## Filenames Data Format

If the message type is F the data portion contains a list of filenames, separated by lf or crlf, that are being requested. The filenames may contain paths, which may be '/' or '\' delimited. The names are in UTF-8 format.

By default the server will send the requested files using Multipart format. The client does not take any action by default, and it is up to the client app to process the message.

## Multipart Data Format

If the message type is M the data portion is in http multipart format, similar to that defined for `enc-type="multipart/form-data"` forms. It differs in that each part is separately delimited, whereas the web standard uses the same delimiter for each part. It is up to the client or server app receiving this message to handle the data and/or files that are sent, by creating a `MultipartManager` object.