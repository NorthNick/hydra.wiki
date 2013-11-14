Exchanging messages between .NET and Java systems is very straightforward if you stick to "simple" types for your messages. "Simple" means classes consisting of fields of value types (integer, boolean, char, floating point types), strings, dates, lists of simple types, or other simple types. Serialisation and deserialisation of these types should be compatible between the two systems.

The main thing to look out for is that messages from one system are recognised by the other. If you are using Publish and Subscribe by Type, then the system looks out for messages whose Topic is the full name of the message type. But it is likely that the equivalent type will have different names in the two systems; for example, Java namespaces often have the full domain name of the organisation in them, e.g. uk.co.shastra.someapp.dtos.MyMessage, while the .NET equivalent might be SomeApp.Dtos.MyMessage - these differ in length and in upper/lower case convention. In order to get around this while allowing each language to use its own conventions, Hydra allows you to override the default message Topic with your own value. So, in this example, we might choose a topic of "someapp.mymessage" and then the Publisher and subscriber declarations would look this this in C# and Java respectively:

```csharp
// C#
string topic = "someapp.mymessage";
var publisher = new Publisher<MyMessage>(_hydraService, topic);
var subscriber = new Subscriber<MyMessage>(_hydraService, topic);

```

```java
// Java
String topic = "someapp.mymessage";
Publisher<MyMessage> publisher = new Publisher<MyMessage>(hydraService, topic);
Subscriber<MyMessage> subscriber = new Subscriber<MyMessage>(hydraService, MyMessage.class, null, null, topic);
```

The Java Subscriber declaration is a little more complex than the C# one owing to the complexities of deserialising generics in Java, which forces many more constructor overloads for the Subscriber class.

If the standard serialisation process does not work for your type, or you just want to do your own thing to ensure that some of the trickier elements transfer properly, like dates, then you can supply your own serialiser implementation to both the .NET and Java classes, using further constructor overloads.

_Hydra Version 2.0_