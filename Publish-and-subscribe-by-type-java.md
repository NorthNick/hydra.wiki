Say you have messages of some Java type MyMessage that you want to publish from one application to any interested subscribers. If your type is serialisable using [Jackson](https://github.com/FasterXML/jackson), then you can use the PubSubByType Hydra facility specially designed for this purpose. This provides Publisher<T> and Subscriber<T> classes used as follows.
 
First you need to create an instance of the Hydra service in both the publishing and subscribing apps. This identifies the set of servers, failover policy between servers, and polling interval. The easiest way to do this is by supplying a list of CouchDb server names and the database used by Hydra ("hydra" below) with this call:

```java
ArrayList<String> servers = new ArrayList<String>(Arrays.asList("server1", "server2"));
hydraService = new StdHydraService(new NearestServerProvider(servers, "hydra"));
```

```java
Publisher<MyMessage> publisher = new Publisher<MyMessage>(hydraService);
MyMessage message = new MyMessage();
// Set message field values
publisher.send(message);
```
In your subscribing app you ask it to listen for incoming messages of type MyMessage by creating a Subscriber<MyMessage> object and handling the MessageOnQueue event:
```java
...
subscriber = new Subscriber<MyMessage>(hydraService, MyMessage.class);
subscriber.addMessageInQueueHandler(new EventHandler<Notification<TSub>>() {
    @Override public void handle(Object source, Notification<MyMessage>> data) {
        SubscriberOnMessageInQueue(sender, data);
    }
});
...
private void SubscriberOnMessageInQueue(object sender, Notification<MyMessage>> data)
{
    switch(message.getKind()) {
        case Kind.OnNext:
            MyMessage message = data.getValue();
            // Code to handle incoming MyMessage objects
        case Kind.OnError:
            Exception ex = data.getException();
            // Code to handle message deseriilisation errors.
    }
} 
```
And that’s it. Each MyMessage object sent by the publisher will raise an event on each subscriber. You can also have as many publishers as you like.
 
This is the very simplest use of Hydra, where publish/subscribe is based entirely on Java data types and messages are broadcast to all the world. More complex usages allow messages to be directed to particular destinations, listeners to pick up only messages from particular sources, bidirectional conversations and so on.

_Hydra Version 2.0_