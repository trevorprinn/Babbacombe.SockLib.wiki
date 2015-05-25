# Discovery Server #

The library includes a couple of classes, `DiscoverServer` and `DiscoverClient`, that can be used to help a client find a server on the LAN without the server needing to have a fixed IP address. Both ends do need to know a UDP port number that us being used for the discovery service.

The `DiscoverClient` broadcasts a UDP packet to the entire LAN containing the name of the service and, if the name matches, the `DiscoverServer` replies with the service name and the port number the service is on. The client obtains the IP Address from the reply's end point.

At the server end, just creating a `DiscoverServer` object is sufficient. At the client end, sending a single request is sufficient. As an example, the server end of the MobileDMX app running on an Android tablet has:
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
	var sep = await c.FindService("MobileDMX");
	if (sep == null) throw new NoServerFoundException();
	using (var client = new Client(sep)) {
		if (!client.Open()) throw new OpenConnectionFailedException();
		...
	}
```
The default time that the client will wait for a reply is 5 seconds. This can be modified by setting the `Timeout` property (in millisecs). Setting it to zero will wait indefinitely.

The server can also be set to advertise the server on a different port to the one it is listening for UDP packets on, by using the `DiscoverServer` constructor that adds the `servicePort` parameter.    