Sometimes networks or machines fail, and a Hydra server may become temporarily unreachable by some of its clients. Because all Hydra messages are delivered to all servers, this need not be a problem: as long as some server is reachable, clients can swap to that one to continue posting and receiving messages.
 
The .NET library for Hydra supports transparent failover. If you have a list of Hydra servers, then you can supply them in the initial HydraService creation as follows:
```csharp
var servers = new List<string> {"server1", "server2"};
_hydraService = new HydraService(new RoundRobinConfigProvider(servers, "hydra"));
```
The first argument can be any IEnumerable<string> and the system will use server1 until it fails, when it will swap to server2, and so on in a round-robin fashion.
 
Behind the scenes there are a few elements to this:

1. The internal polling system notifies the RoundRobinConfigProvider if the server it is polling is not responding.
2. The RoundRobinConfigProvider monitors notifications from all the pollers in the app, and decides whether to swap server or not. If it feels there is a sufficiently serious problem, it switches the app to use a different server.
3. Every time the poller polls, it first checks to see if the application server has changed since the last poll. If it has, then it uses the new server.
 
The RoundRobinConfigProvider class is not very clever about server switching: when notified of an error from the currently active server, it switches to the next one in the provided list. A better system would actively check the state of the servers in the background and make active decisions about which one to use. Fortunately RoundRobinConfigProvider is just an implementation of the IConfigProvider interface, and a better implementation can be swapped in.
 
Note that failure to send a message notifies the IConfigProvider, and also raises an error to the client. This means that there is a good chance that retrying a failed send will work. It might be useful to add a retry into the main sending code and only raise an error if repeated retries fail.
