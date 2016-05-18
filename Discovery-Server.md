# Discovery Server #

The library includes a couple of classes, `DiscoverServer` and `DiscoverClient`, that can be used to help a client find a server on the LAN without the server needing to have a fixed IP address. Both ends do need to know a UDP port number that is being used for the discovery service.

The `DiscoverServer` broadcasts a UDP packet to the entire LAN containing the name of the service. The `DiscoverClient` waits for a packet containing the name of the service it wants and obtains the IP Address from the packet's end point.

At the server end, just creating a `DiscoverServer` object is sufficient. At the client end, calling `FindService` is sufficient. As an example, the server end of the [MobileDMX app](http://mobiledmx.com) running on an Android tablet or iPad has:
```C#
public class MdmxServer : Server {
	private DiscoverServer _discover;

	public MdmxServer(int port) : base(port) {
		_discover = new DiscoverServer(port, "MobileDMX");

		...
	}

	protected override void Dispose(bool disposing) {
		base.Dispose(disposing);
		_discover.Dispose();
	}
}
```
This allows a PC client to connect to the server using something like:
```C#
DiscoverClient c = new DiscoverClient(port);
var sep = await c.FindServiceAsync("MobileDMX");
if (sep == null) throw new NoServerFoundException();
using (var client = new Client(sep)) {
	if (!client.Open()) throw new OpenConnectionFailedException();
	...
}
```
The default time that the client will wait for a reply is 5 seconds. This can be modified by setting the `Timeout` property (in millisecs). Setting it to zero will wait indefinitely.

The default time between broadcasts by the server is 1 second. This can be modified by setting the `BroadcastRate` property, in millisecs.

The server can also be set to advertise the server on a different port to the one it is listening for UDP packets on, by using the `DiscoverServer` constructor that adds the `servicePort` parameter.    