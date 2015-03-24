# SockLib

Socklib is a .net 4.5 dll that manages data and file transfer transactions between a client and a server. The library is used at both the server and client side.

Each transaction consists of a request message sent by the client, and a reply message sent back from the server.

The operation is similar to that of a Web client/server, the server serving up data rather than pages. Each client object should be used for only one transaction. Once the reply is received it should be disposed of, and a new client object created to send further messages.

## Messages

Several different types of message can be sent - each can be used by the client and the server.

Type|Use
----|---
Text|Sending some UTF-8 text.
Status|Can be used as a text reply from the server to indicate a status and a text description of it.
Unicode|Sending some Unicode text.
Xml|Sending an XML document.
Binary|Sending binary data.
Filenames|Sending a list of filenames to be retrieved (automatically by the server).
Multipart|Sending multiple sets of text, binary and/or file contents.

All messages contain header data with these fields:

Field|Type|Meaning
-----|----|-------
Type|MessageTypes enum|The type of message.
Command|string|Optional command to identify the action the other end should take.
Id|string|Optional unique identifier for the client across transactions.

Each message type has two classes associated with it, one for sending a message, derived from `SendMessage`, and the other for receiving it, derived from `RecMessage`.

The header data in the table above for received messages is stored in a separate `RecMessageHeader` object within the `RecMessage` object.

The other data in a `SendMessage` or `RecMessage` object depends on the class, which depends on the message type.

If the Id is not specified by the client, the server will supply a unique id in the reply.

## Client side

Transactions are always initiated by the client app. A transaction consists of one message being sent by the client, and a reply being received from the server. A `Client` object is used to manage the transaction, and should be used only for one transaction.

An example of the client code for a simple transaction:

    using (Client c = new Client(hostname, port)) {
    	var msg = new SendTextMessage("Hello", "This is me");
		var reply = c.Transaction(msg);
		MessageBox.Show(((RecTextMessage)reply).Text);
    }
    
This sends a text message with the command "Hello" and the text "This is me" to the server. It expects a text message back from the server, and displays it.

## Server side

The server is started by creating a `Server` object. This listens on the specified port and handles messages as they are received, sending back replies.

Although in the example the client sends a `SendTextMessage` the server receives it as a `RecTextMessage`. Similarly the `SendTextMessage` the server sends as a reply is received as a `RecTextMessage` by the client.

A example of a simple handler for the client above:

	var server = new Server(port);
	server.MessageReceived += (object s,Server.MessageReceivedEventArgs e) => {
		if (e.Message.Header.Command != "Hello") return;
		var r = new SendTextMessage("Ack");
		var m = (RecTextMessage)e.Message;
		r.Text = m.Text == "This is me" ? "I knew that" : "Who are you?";
		e.Reply = r;
	};

If the message command is not "Hello" a default blank `SendTextMessage` is returned. (**This may be changed later to return a status message by default**).

## Deriving classes

Classes can be derived from `Client` and `Server` to handle events or add application specific functionality. The same is true of the messages sent, which are themselves derived from `SendMessage`. However, it is not possible to derive new classes from `RecMessage` as the client and server need create and handle these internally.