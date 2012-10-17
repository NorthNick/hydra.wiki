Sometimes networks or machines fail, and a Hydra server may become temporarily unreachable by some of its clients. Because all Hydra messages are delivered to all servers, this need not be a problem: as long as some server is reachable, clients can swap to that one to continue posting and receiving messages.

## Nearest server failover
The NearestServerProvider actively checks the state of all servers in the background and makes active decisions about which one to use. It is created as follows:
```csharp
var servers = new List<string> {"server1", "server2"};
_hydraService = new HydraService(new NearestServerProvider(servers, "hydra"));
```
NearestServerProvider periodically executes a query on each of the servers. If one of them is significantly faster to respond than the current server, it will switch. This means that a temporary local server failure will cause the system to switch to a more distant one, but then switch back when the local server comes back on line. It only switches if a server is significantly faster, to prevent constant flitting between two servers with similar response times.
 
##Preferred server failover
Sometimes you want some control over which server should be used: you might want the client to use a server on the local network if it is available, and only failover to a more remote server if the local one goes down. PreferredOrderProvider gives this ability. It is created just as the other config providers:
```csharp
var servers = new List<string> {"server1", "server2"};
_hydraService = new HydraService(new PreferredOrderProvider(servers, "hydra"));
```
It polls the given list of servers, just like NearestServerProvider, but it always uses the first working server in the list, regardless of response time. If that server fails, it will switch to one further down the list, and switch back when an earlier one in the list becomes available.

Note that, under either failover mechanism, failure to send a message causes Hydra to try sending to other servers until it finds one that responds. If all are offline, then an error is raised to the client.

_Hydra Version 0.5_