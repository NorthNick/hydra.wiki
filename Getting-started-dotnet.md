##Installation
Before you can start coding in .NET you will need to:

1. Install CouchDb. Follow the instructions [here](https://github.com/NorthNick/hydra/blob/master/CouchDb/Readme.txt) to install and configure the latest CouchDb. It does not matter whether you install a Windows or *NIX version, as long as your client machines can make HTTP calls to it.
2. Get the binaries. The simplest way to do this is to download the latest [NuGet](http://www.nuget.org) packages in Visual Studio. Search for Hydra-PubSubByType or Hydra-Conversations (see the examples below for which one you need, or get both - they are not large). These will fetch Hydra-Messaging, the core Hydra functionality. Alternatively, you can fetch the code and compile it yourself.

##Examples
The core part of Hydra is extremely flexible in construction, sending and delivery of messages. But the most common scenarios have been packaged up into easy-to-use functionality to make life simpler.

###Publish and Subscribe by Type
As the name implies, this allows one set of clients to publish messages of a particular .NET type, and another set to subscribe for messages of that type. The key code to make it possible is in the Hydra-PubSubByType NuGet package, and the Hydra source code contains an example of its use in the PubSubByTypeExample project. The principles of use are on the [Publish and subscribe by type](Publish-and-subscribe-by-type) page.

###Conversations
These represent point-to-point message exchange where a single client exchanges messages with a single server (though Conversations can also involve more parties). The key code is in the Hydra-Conversations package, and the source code contains an example in the three ConversationExampleXXX projects. Principles of use are on the [Conversations](conversations) page.

_Hydra Version 2.0_
