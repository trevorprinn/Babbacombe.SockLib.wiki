# Message Types

## Base message classes

All messages have a Send form and a Receive form.

Send forms are all derived from the abstract class `SendMessage`, and the corresponding Receive forms are all derived from `RecMessage`.

These base classes both have the properties:

Property|Type
--------|----
Command|string
Id|string
Type|MessageTypes

`RecMessage` also has a `Header` property which contains the same Command, Id and Type data.

The `Type` property defines which classes handle the message:

Type|Send class|Receive class
----|----------|-------------
Text|SendTextMessage|RecTextMessage
Status|SendStatusMessage|RecStatusMessage
Unicode|SendUnicodeMessage|RecUnicodeMessage
Xml|SendXmlMessage|RecXmlMessage
Binary|SendBinaryMessage|RecBinaryMessage
Filenames|SendFilenamesMessage|RecFilenamesMessage
Multipart|SendMultipartMessage|RecMultipartMessage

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

## Status Messages

## Unicode Messages

The same as Text Messages, but the text is managed as Unicode, rather than UTF-8.

## Xml Messages

The same as Text Messages, but there is an extra property, `Document`, that allows an `XDocument` object to be sent and received conveniently.

## Binary Messages

These are used to send and receive binary data in a message. The data can be set and retrieved in one of two ways, either by using the `Data` property, or the `Stream` property. `Data` allows a byte array to be set or retrieved, and `Stream` is available for larger amounts of data that shouldn't be stored in memory in their entirety.

## Filenames Messages

These are used to send a list of filenames, and when received by a server, to automatically send the files to the client as a Multipart Message.

A server might send out a filenames message to a client to provide a list of files available for download, for example. The client may then send back another filenames message with the files it requires, which the server will automatically service. An app can handle the server's `FilenamesMessageReceived` event to modify the action that is carried out, and prevent the files being sent automatically.

If a client receives a Filenames message, and wants to use it to send a set of files to the server, it can call `RecFilenamesMessage.GetDefaultMessage()` on the message it receives to construct a `SendMultipartMessage` that will send them.

Thought needs to be given when constructing a `SendFilenamesMessage` to ensure that the filenames are meaningful on the machine that will be sending the files. Conversions between Windows and Linux filepath conventions are carried out automatically as far as possible.



  