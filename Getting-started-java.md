##Installation
Before you can start coding in Java you will need to:

1. Install CouchDb. Follow the instructions [here](https://github.com/NorthNick/hydra/blob/master/CouchDb/Readme.txt) to install and configure the latest CouchDb. It does not matter whether you install a Windows or *NIX version, as long as your client machines can make HTTP calls to it.
2. Get the binaries. The simplest way to do this will as a Maven dependency, using the POM XML below. Alternatively, you can fetch the code and compile the hydra project yourself.

```xml
<dependency>
  <groupId>uk.co.shastra.hydra</groupId>
  <artifactId>hydra</artifactId>
  <version>2.0.0</version>
</dependency>
```

##Examples
The core part of Hydra is extremely flexible in construction, sending and delivery of messages. But the most common scenarios have been packaged up into easy-to-use functionality to make life simpler.

###Publish and Subscribe by Type
As the name implies, this allows one set of clients to publish messages of a particular Java type, and another set to subscribe for messages of that type. The key code to make it possible is in the Hydra package, and the Hydra source code contains an example of its use in the hydra-examples project, in the uk.co.shastra.hydra.pubsubbytypeexample package. The principles of use are on the [Publish and subscribe by type](Publish-and-subscribe-by-type-java) page.

###Conversations
These represent point-to-point message exchange where a single client exchanges messages with a single server (though Conversations can also involve more parties). The key code is in the Hydra package, and the source code contains an example in the hydra-examples project, in the uk.co.shastra.hydra.conversationexamplexxx packages. Principles of use are on the [Conversations](conversations-java) page.

_Hydra Version 2.0_
