Messaging systems should support different kinds of communication between apps. An important requirement is to allow two applications to hold a conversation, where a conversation is a sequence of messages between two specified parties, tied together in some way way so that they can all be identified as part of the same conversation. Applications should be able to hold multiple simultaneous conversations without any possibility of messages from different conversations becoming mixed up.
 
There are two elements to the Hydra conversation convention: the Switchboard and the Conversation. Any application taking part in conversations instantiates a Switchboard object per conversation type to manage them: this listens for new incoming calls, sets up new outgoing ones, and ensures that messages are routed to the right Conversation objects. Each conversation is handled by a Conversation object: it receives incoming messages, raising them to its owner, and sends outgoing ones, tagging them with the right routing information. The information passed back and forth during a conversation consists of serialised objects of some chosen type – so the Switchboard and Conversation classes are generic, being parameterised by the chosen type.
 
Typically a conversation participant will have a class of either client or server objects that are responsible for handling a conversation: they will listen out for messages, process them appropriately, and send replies as necessary. These objects will have a Conversation object injected into them: this will raise incoming messages and be used to send outgoing ones. If the application initiates conversations, it will use the Switchboard to create a new Conversation object and then pass it to a newly created client object to handle the conversation; if the application responds to conversation requests, then its Switchboard will hand out a new Conversation object when a request comes in, the application will create a server object and then pass it the Conversation object and let the server handle the conversation from there.
 
Some code should make this more concrete. Say we have a simple conversation whose messages are objects of the ConversationDto type below:
```java
public class ConversationDto{
    public MessageTypes messageType;
    public String data;
    // Plus getters and setters in the usual manner
}

public enum MessageTypes{
    INIT,
    ACK,
    REQUEST,
    RESPONSE,
    END
}
```
 
The idea here is that the client sends an initial INIT message with any initial data needed to set up the conversation; the server responds with an ACK; the client then sends a series of REQUESTS, containing data; the server responds to each one with a RESPONSE, containing the reply data; and then the client finally sends an END message.
 
For the purposes of illustration let's say that the client side of the application is an AWT app that creates a new Conversation when the user clicks a button. Then the form code will look like this:
```java
public class ConversationClient {
    private Switchboard<ConversationDto> switchboard;

    public ConversationClient()
    {
        HydraService hydraService = new StdHydraService(...);
        switchboard = new Switchboard<ConversationDto>(hydraService, ConversationDto.class, "AppendClient");
    }

    private void newBtnClick(ActionEvent ae)
    {
        Conversation<ConversationDto> client = switchboard.newConversation("AppendServer");
        AppendClientUi clientUi = new AppendClientUi();
        clientUi.init(client, suffixBox.getText());
        frame.add(clientUi);
        frame.validate();
        frame.repaint();
    }

}
```
Form initialisation creates a Switchboard<ConversationDto> object, handing it a StdHydraService object (see [Publish and subscribe by type](publish-and-subscribe-by-type-java) for more on this), and telling it that the name of this application is AppendClient. This will cause the Switchboard to listen out for ConversationDto messages sent to AppendClient. When the user clicks the button to start a new conversation, the application uses the Switchboard to create a new Conversation object, giving it the remote party for the conversation as an argument: AppendServer in this case. This is handed to a newly created AppendClientUi object, which is added to the form for the user to monitor the conversation.
 
The AppendClientUi is a JPanel in this simple example. This has some labels to show the state of the conversation and a couple of buttons to allow the user to send new requests or end the conversation. The code behind looks like this:
```java
public class AppendClientUi extends JPanel {

    private Conversation<ConversationDto> conversation;
    private Subscription subscription;

    public AppendClientUi()
    {
        super();
        // Code to set up the JPanel
        createUi();
    }

	public void init(Conversation<ConversationDto> conversation, String suffix) {
		handleLbl.setText(handleLbl.getText() + " " + conversation.getHandle());
		suffixLbl.setText(suffixLbl.getText() + " " + suffix);

        this.conversation = conversation;
        subscription = ObservableUtils.skipErrors(conversation.getObservable()).subscribe(new Action1<ConversationDto>() {
			@Override public void call(ConversationDto dto) { onNext(dto); }
		});
        
        ConversationDto dto = new ConversationDto();
        dto.setMessageType(MessageTypes.INIT);
        dto.setData(suffix);
        try {
			conversation.send(dto);
		} catch (Exception e) {}
	}

    private void onNext(ConversationDto message)
    {
        responseLbl.setText(String.format("Last response: %1$s, %2$s", message.getMessageType(), message.getData()));
    }

	private void requestBtnClick(ActionEvent ae) {
		ConversationDto dto = new ConversationDto();
		dto.setMessageType(MessageTypes.REQUEST);
		dto.setData(requestBox.getText());
		try {
			conversation.send(dto);
		} catch (Exception e) {}
	}
	
	protected void endBtnClick(ActionEvent ae) {
		ConversationDto dto = new ConversationDto();
		dto.setMessageType(MessageTypes.END);
        try {
			conversation.send(dto);
		} catch (Exception e) {}
        subscription.unsubscribe();
        conversation.close();;
	}
}
```
In the init method, the object populates the labels with some conversation properties, saves the conversation to a class variable, subscribes to the conversation's messages, and then uses the conversation object to send an INIT message to the server. The subscription needs a little explanation as it uses the Java [Reactive Extensions](https://github.com/Netflix/RxJava): the getObservable methods gets the incoming message stream from the conversation; the skipErrors methods filters out errors to make the example simpler; the subscribe method then tells it call onNext for each message that comes in; and the subscription result is a Subscription that we unsubscribe from when we want to stop listening for new messages.
 
The onNext method will now be called for every incoming message in this conversation, and we just show the message type and data in the UI. The button click methods send self-explanatory messages using the conversation object, with the endBtnClick method tidying up the subscription and conversation. (When the conversation is closed, it notifies the switchboard that it is shutting down, all further incoming messages in its conversation are quietly dropped, and attempts to send further messages are ignored.)
 
Now for the server side of the application. This is also an AWT app, but has no UI other than a blank form. The code behind the form is very simple:
```java
public class ConversationServer
{
    private HashSet<AppendServer> servers = new HashSet<AppendServer>();

    public ConversationServer()
    {
        StdHydraService hydraService = new StdHydraService(...);
        new Switchboard<ConversationDto>(hydraService, ConversationDto.class, MyName).
            getObservable().
            subscribe(new Action1<Conversation<ConversationDto>>() {
                @Override public void call(Conversation<ConversationDto> conversation) { onNext(conversation); }
            });
    }

	private void onNext(Conversation<ConversationDto> conversation)
	{
		servers.add(new AppendServer(conversation));
	}
}
```
The initialisation code creates a Switchboard that listens for messages to AppendServer. The subscribe call ensures that onNext will be called whenever a new conversation is started up, being passed the Conversation object. (Note that the Switchboard instance on the application side also notifies of any new conversations that are started up, but we chose to ignore them, as we're not expecting any incoming conversations to the AppendClient app.) OnNext just creates a new AppendServer object, passes it the conversation, and adds it to a collection in the form to keep it alive.
 
The AppendServer class does all the hard work. As you might guess from the name, it appends a string to the Data of incoming REQUEST messages, and sends the result in a RESPONSE. The string appended is the getData() value in the first INIT message. The code is as follows:
```java
public class AppendServer {
    private final Conversation<ConversationDto> conversation;
    private final Subscription subscription;
    private String suffix;

    public AppendServer(Conversation<ConversationDto> conversation)
    {
        this.conversation = conversation;
        subscription = ObservableUtils.skipErrors(conversation.getObservable()).subscribe(new Action1<ConversationDto>() {
			@Override public void call(ConversationDto message) { onNext(message); }
		});
    }

    private void onNext(ConversationDto message)
    {
        // Ignore invalid messages
		try {
	        switch (message.getMessageType()) {
	                case INIT:
	                suffix = message.getData();
	                ConversationDto dtoInit = new ConversationDto();
	                dtoInit.setMessageType(MessageTypes.ACK);
					conversation.send(dtoInit);
	                break;
	            case REQUEST:
	            	ConversationDto dtoReq = new ConversationDto();
	                dtoReq.setMessageType(MessageTypes.RESPONSE);
	                dtoReq.setData(message.getData() + suffix);
	                conversation.send(dtoReq);
	                break;
	            case END:
	                subscription.unsubscribe();
	                conversation.close();
	                break;
	            default:
	            	break;
	        }
		} catch (Exception e) {}
    }
}
```
I'm sure this needs almost no explanation by now. As before the object subscribes to conversation messages. OnNext just processes each message as it comes in, sending a reply if appropriate. Again we use SkipErrors to jump over any error messages.
 
So that's it: conversations made (relatively) simple. The idea is that your code can be devoted almost entirely to just processing messages in a single conversation without having to worry about which messages belong to which conversation: every conversation is encapsulated in an object that ensures you only get the messages meant for you, and can only send messages to the right recipient.
 
There are a few other bits and pieces I haven't gone into here. For example, the Switchboard creation call allows customisation to enable discrimination between different kinds of conversation that use the same message type, or message serialisation using something other than the default HydraJsonSerializer.

_Hydra Version 2.0_
