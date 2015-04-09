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

