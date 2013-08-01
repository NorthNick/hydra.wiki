See the [Background](background) page for more information.

If you want to dive straight in and get coding, see the [Getting Started in .NET](Getting-started-dotnet) or [Getting Started in Java](Getting-started-java) page.

See [Failover](failover) for information on how Hydra clients can transparently switch servers in case of failures.

See [Mongrel Messaging](mongrel-messaging) for exchanging messages between .NET and Java systems.

See [Scavenger Service](the-scavenger-service) for details of a .NET service to maintain the database.

An [FAQ](faq) is gradually being constructed as people experience and overcome problems.

For more detail on how Hydra works, see [How Hydra works Part 1](how-hydra-works-part-1) for background on CouchDb as it relates to Hydra, and [How Hydra works Part 2](how-hydra-works-part-2) for the design details.
 
## Code and documentation versions
Documentation usually relates to the latest released version of Hydra. If the code and documentation change then the documentation page will have a footnote stating the first version of Hydra to which it applies. If that version is not yet released, then the documentation applies to the latest code in the repository. If your downloaded version of the code is earlier than the Hydra version in the documentation footnote, then check back through the wiki page history to find the documentation that applies to your code.
 
## Third party libraries
Hydra uses the following libraries from other sources.
* [Loveseat](https://github.com/soitgoes/LoveSeat). C# client for CouchDb access.
* [Json.NET](http://json.codeplex.com/). The well-known JSON serialiser for .NET. Used by Loveseat, and directly in Hydra.
* [The Reactive Extensions (Rx)](http://msdn.microsoft.com/en-us/data/gg577609). Microsoft's event-based programming framework. Rx is not absolutely critical to Hydra, but the philosophy fits well with a messaging system, so Hydra message streams are exposed as both events and IObservables.
* [Ektorp](http://www.ektorp.org/). Java persistence API that uses CouchDb as storage engine.
* [Jackson](https://github.com/FasterXML/jackson). JSON serialiser for Java.  This is used within Ektorp, and by Hydra itself.
* [RxJava](https://github.com/Netflix/RxJava). Java implementation of the Reactive Extensions.

##Acknowledgements
While Hydra is my own work, developed in my own time, it was created in response to issues arising in my work at Orbis Investment Advisory Limited, and test versions run on the organisation's computers and networks. My thanks go to Orbis for supporting and tolerating all sorts of computing experiments over the years.

The Hydra logo was created by Matt Rose. Many thanks to him for his time and talent.

_Hydra Version 2.0_