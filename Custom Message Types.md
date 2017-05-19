# Custom Message Types

You can create your own message types by overriding `SendMessage` and `RecMessage`, or any of their derived types. You need to override the `MessageType` property in each of them with a character to identify your message type. This cannot be the same as any of the built in ones. The message type is not case sensitive, so you could create one with 't', which would be distinct from 'T'.

For the Send you need to also override the `SendData` method by writing your data to the stream passed into the method. If you are deriving from, for example, `SendTextMessage` you can do this by setting the `Text` property, if you wish. 

The Receive is a little more complicated. You have to provide a constructor that accepts a `RecMessageHeader` and a `Stream` as parameters. You should call the base constructor with the same parameters. The Stream will be accessible later in the protected `Stream` property. You should add methods and properties to access the data in the stream.

To have the receive message object created when a message is received you also need to register the Custom Message type by adding it to `RecMessage.CustomMessages`. This is a static dictionary, not specific to any particular server or client in the application.

## Zip Messages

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

## JSON Messages

Another facility that might be useful is that to send and receive messages in JSON format, perhaps automatically creating the JSON from a model, and recreating that model at the receiver. This was not built in to the library because it would require a reference to the Newtonsoft.Json library, which might not be used in some applications. However, it is easy to add it to the application and register it as a custom message type.

First, add a reference in your application to the Newtonsoft.Json library via NuGet.

In this case, the data sent will be in Text format, so the JSON message classes will be derived from Text messages.

~~~C#
public class SendJsonMessage : SendTextMessage {
    public SendJsonMessage(string command, object data)
        : base(command, JsonConvert.SerializeObject(data)) { }

    protected override char MessageType => 'J';
}
~~~
Any object passed into the constructor will be serialised and sent as JSON.

~~~C#
public class RecJsonMessage : RecTextMessage {
    public RecJsonMessage(RecMessageHeader header, Stream stream) : base(header, stream) { }

    public T GetData<T>() => JsonConvert.DeserializeObject<T>(Text);

    public object GetData() => JsonConvert.DeserializeObject<dynamic>(Text);
}
~~~
The object is reconstructed from JSON by calling one of the `GetData` methods, either into the same model, or a dynamic object.

Any receiving app also needs to register the message type:
~~~C#
RecMessage.CustomMessages.Add('J', typeof(RecJsonMessage));
~~~  