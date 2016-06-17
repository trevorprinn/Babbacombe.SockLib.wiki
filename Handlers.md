# Events and Handlers

A server or client has two ways of managing the receipt of a message. One is to add event handlers (or override the equivalent `On...` methods), and the other is to add a delegate, a command handler, to react to a specific command.

Normally, it is much easier to create handlers than respond to the events. It also makes for cleaner code.

## Using Events in a Server

In the absence of a command handler, a server will first check whether the message is a Filenames message. If it is, it will raise the `FilenamesMessageReceived` event after automatically creating a reply that will send a Multipart message containing the contents of the files named in the request (by calling `RecFilenamesMessage.CreateDefaultMessage()`). An app can handle the event to change the reply, or to set it to null (a server should only do the latter if it knows the client is in Listening mode).

If the message received is not a Filenames message, or it was and the reply has been set to null, the server raises a `MessageReceived` event. The app would normally check the command field, and/or the type of message, to create a reply (or take some other action).

This means that the event handler is likely to contain a large switch statement based on the command sent in the message.

(NB rather than reacting to events, an app could subclass the `Server` and override the `OnFilenamesMessageReceived` and/or `OnMessageReceived` methods). 

## Using Command Handlers in a Server

To avoid having to create this switch statement, and to make it clearer what type of message is expected for each command, the app can add a delegate to the `Handlers` property in the `Server`. This property is a `Dictionary` of typed delegates keyed on the Command `string`. If a handler exists for the message the delegate will be called instead of raising any events.   

For example:
```C#
...
	Server server = new Server(9000);
	server.Handlers.Add("SendHelp", sendHelp);
	server.Handlers.Add<RecBinaryMessage>("Updates", updatesReceived);
...

private SendMessage sendHelp(ServerClient sc, RecMessage request) {
	return new SendTextMessage("Help", "Sorry, you are on your own");
}

private SendMessage updatesReceived(ServerClient sc, RecBinaryMessage message) {
	var updates = message.Stream;
	// Write the updates into a database, or something
	...
	// A client sending this message is assumed to be in Listening mode
	return null; 
}
```
will automatically respond to "SendHelp" or "Updates" messages without calling `OnMessageReceived` or raising `MessageReceived`. If a command is received that has no handler the events are raised.

If the returned message is `null`, no reply would be sent (often the required reaction when the client is in Listening mode, and is just sending information to the server).

## Using Events in a Client

A client in Transaction mode doesn't get any events on receipt of a message, as the reply message is the return value from the `Transaction()` call.

In Listening mode, a client (without any command handlers) will receive a `MessageReceived` event for each message received from the server.

As with the Server, this is likely to result in a handler that contains a large `switch` statement.

## Using Command Handlers in a Client

The Client has a `Handlers` property that operates in a similar way to that of the Server. The main difference is that the return value from the handler is `void`, as it would be meaningless in Transaction mode, and can be accomplished by sending the message within the handler in Listening mode.

As a listening mode example:

```C#
...
	Client client = new Client(..., Client.Modes.Listening);
	client.Handlers.Add<RecTextMessage>("Help", displayHelp);
	client.Handlers.Add("UpdateMe", sendUpdates);
...
private void displayHelp(Client c, RecTextMessage msg) {
	var help = msg.Text;
	MessageBox.Show(help);
}

private void sendUpdates(Client c, RecMessage msg) {
	byte[] data = GetUpdates();
	var reply = new SendBinaryMessage("Updates", data);
	c.SendMessage(reply);
}
	
```
Note that, unlike the server handlers, client handlers do not return a message to be sent. If a client in Listening mode should wish to send a message back to the server it can call `SendMessage()` within the handler.

In Transaction mode a client will not, by default, call any handlers. One way to call a handler in this mode is to call the `CallHandler()` method after the `Transaction()` call, passing in the reply received from the server, for example:

```C#
var reply = client.Transaction(new SendTextMessage("SendHelp"));
bool handled = client.CallHandler(reply);
```

The other is to set the client's `AutoHandle` property to `true` (it is `false` by default). This will call any handler that has been set up for the reply automatically during the transaction. After any `Transaction()` call has completed the client's `AutoHandled` property is set to `true` if the reply has been handled, and `false` otherwise. The `AutoHandle` and `AutoHandled` properties are not used in Listening mode.  

## Asynchronous Handlers

The handlers described above are called on the thread that manages receipt of messages. In Listening mode, when using pings, a handler that takes a long time to run can cause the far end to not receive replies to its pings in time, and thus make it close the connection. When used in this mode, both the client and the server should use Asynchronous handlers for messages that could take more than, say, half the ping timeout period to process.

Asynchronous handlers are the same as synchronous handlers except that the return value is always an untyped `Task`. This means that if the server wants to send a reply to a client message in a handler it must use `SendMessage`, as it cannot return a message to be sent automatically. Like synchronous handlers, asynchronous handlers can be typed. They are added by calling `AddAsync`, rather than `Add`, on the handlers connection.  

An example of an asynchronous handler on a server:

```C#
...
	Server server = new Server(9000);
	server.Handlers.AddAsync<RecBinaryMessage>("Process", longJob);
...
private Task longJob(ServerClient client, RecBinaryMessage msg) {
	doTonsOfProcessing(msg.Stream);
	return null;
}
```
and another on a client, this time including some async processing:
```C#
...
	Client client = new Client(..., Client.Modes.Listening);
	client.Handlers.AddAsync<RecTextMessage>("GetInfo", sendInfoToServer);
...
private async Task sendInfoToServer(Client client, RecTextMessage msg) {
	foreach (var line in msg.Lines) {
		var info = await gatherInfo(line);
		if (info != null) client.SendMessage(packageup(info));
	}
}
```
**Note: Asynchronous handlers should never be used for handling transactional messages in a server.**