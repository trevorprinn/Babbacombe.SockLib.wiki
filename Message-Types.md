# Message Types

## Base message classes

All messages have a Send form and a Receive form.

Send forms are all derived from the abstract class `SendMessage`, and the corresponding Receive forms are all derived from `RecMessage`.

These base classes both have the properties:

Property|MessageType
--------|----
Command|string
Id|string
Type|char

`RecMessage` also has a `Header` property which contains the same Command, Id and Type data.

The `MessageType` property defines which classes handle the message:

MessageType|Data|Send class|Receive class
-----|----|----------|-------------
T|Text|SendTextMessage|RecTextMessage
S|Status|SendStatusMessage|RecStatusMessage
U|Unicode|SendUnicodeMessage|RecUnicodeMessage
X|Xml|SendXmlMessage|RecXmlMessage
B|Binary|SendBinaryMessage|RecBinaryMessage
F|Filenames|SendFilenamesMessage|RecFilenamesMessage
M|Multipart|SendMultipartMessage|RecMultipartMessage
@|Internal|Not applicable|Not applicable

In addition to these MessageTypes, [custom message types](#CustomMessages) can also be defined for an application.

## Text Messages

`SendTextMessage` constructors:

`SendTextMessage()`
Creates an empty message (ie the Command and Text properties need to be set up separately).

`SendTextMessage(string command, string text = null)`
Creates a message with the Command and Text properties set up.

Properties of `SendTextMessage` and `RecTextMessage`:

Property|Type
--------|----
Text|String

`RecTextMessage` also has a `Lines` property that gets the text as a set of lines. 

To send a bare command, with no data, just create a `SendTextMessage` without any text, e.g. `new SendTextMessage("QuickMarch")`.

## Status Messages

## Unicode Messages

The same as Text Messages, but the text is managed as Unicode, rather than UTF-8.

## Xml Messages

The same as Text Messages, but there is an extra property, `Document`, that allows an `XDocument` object to be sent and received conveniently.

## Binary Messages

These are used to send and receive binary data in a message. The data can be set and retrieved in one of two ways, either by using the `Data` property, or the `Stream` property. `Data` allows a byte array to be set or retrieved, and `Stream` is available for larger amounts of data that shouldn't be stored in memory in their entirety. The message receiver does not have to handle the data in the same way as the sender (a sender could use the `Data` property and the receiver treat it as a Stream, for example).

## Filenames Messages

These are used to send a list of filenames, and when received by a server, to automatically send the files to the client as a Multipart Message.

A server might send out a Filenames message to a client to provide a list of files available for download, for example. The client may then send back another filenames message with the files it requires, which the server will automatically service. An app can handle the server's `FilenamesMessageReceived` event to modify the action that is carried out, and prevent the files being sent automatically.

If a client receives a Filenames message, and wants to use it to send a set of files to the server, it can call `RecFilenamesMessage.GetDefaultMessage()` on the message it receives to construct a `SendMultipartMessage` that will send them.

Thought needs to be given when constructing a `SendFilenamesMessage` to ensure that the filenames are meaningful on the machine that will be sending the files. Conversions between Windows and Linux filepath conventions are carried out automatically as far as possible.

An example scenario might be:

1.  Client sends a TextMessage with the command *GetFilenames* and no text.
2. The server replies with a TextMessage with the command *AvailableFiles* and csv text listing a set of full server pathnames, last modified dates and a checksum.
3. The client parses the list, compares the file details with those it has and sends a Filenames message with no command and the file paths it received from the server for the files it needs to update.
4. The server automatically constructs a Multipart message with the command *FileData* containing the contents of the files and sends it to the client.
5. The client creates a `MultipartManager` object to write the files to its disk.

Obviously, this would be a hacker's dream, so an application containing a server that allows the default processing should never be connected to the internet (in fact, for any reasonable level of safety you should never connect a SockLib server port directly to the internet - use a VPN if remote access is required).

## Multipart Messages

Multipart messages allow multiple items of data to be sent in a single message. The items can be named text items, binary data or the contents of files.

When file contents are sent and received, streams are used so that entire file contents do not need to be assembled in memory. When binary data is sent and received, it can be managed as a stream or as an array of bytes, depending on convenience and the amount of data.

## Internal Messages

Internal messages are used to send information that is shared internally by the server and client. Examples are the ping and ping reply messages, and messages that tell the server the mode that a client is in. They cannot be seen, sent or processed outside of the library. In a future version they will also be used to set up and manage encryption. 

## Custom Messages <a name="CustomMessages"></a>

You can create your own message types by overriding `SendMessage` and `RecMessage`. You need to override the `MessageType` property in each of them with a character to identify your message type. This cannot be the same as any of the built in ones. The message type is not case sensitive, so you could create one with 't', which would be distinct from 'T'.

For the Send you need to also override the `SendData` method by writing your data to the stream passed into the method.

The Receive is a little more complicated. You have to provide a constructor that accepts a `RecMessageHeader` and a `Stream` as parameters. You should call the base constructor with the same parameters. The Stream will be accessible later in the protected `Stream` property. You should add methods and properties to access the data in the stream.

To have the receive message object created when a message is received you also need to register the Custom Message type by adding it to `RecMessage.CustomMessages`. This is a static dictionary, not specific to any particular server or client in the application.

For example, you may want to create a message type that zips up binary data before sending, and unzips it when the message is received. This could have the Message Type 'Z'.

The send message class could be:
~~~C#
using ICSharpCode.SharpZipLib.GZip;
...
public class SendZipMessage : SendMessage {
    private Stream _inStream;

    public SendZipMessage(string command, Stream stream) : base() {
        Command = command;
        _inStream = stream;
    }

    protected override char MessageType => 'Z';

    protected override void SendData(Stream stream) {
        using (var zs = new GZipOutputStream(stream)) {
            zs.IsStreamOwner = false;
            _inStream.CopyTo(zs);
            zs.Finish();
        }
    }
}
~~~
and the corresponding receive message class:
~~~C#
using ICSharpCode.SharpZipLib.GZip;
...
public class RecZipMessage : RecMessage {
	public RecZipMessage(RecMessageHeader header, Stream stream) : base(header, stream) { }

	public Stream GetDataStream() {
        return new GZipInputStream(Stream);
	}
}
~~~
A call to register the message type should be added before it is used for the first time.
~~~C#
RecMessage.CustomMessages.Add('Z', typeof(RecZipMessage));
~~~
Only the application receiving the messages needs to register them.
  