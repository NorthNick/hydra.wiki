Work is in progress to allow Hydra messages to have attachments. .NET and Java code can be found in the Attachments GitHub branch, but it cannot be released until CouchDb implements some missing functionality - see below.

An attachment can be any string, byte array, or arbitrary stream of data, allowing you to add files or any other annotations you want to your messages. On receipt, Hydra messages come with a list of attachment _stubs_, where each stub gives the name and content type of an attachment. You can then fetch any attachments that you want with a separate call to Hydra. Attachments therefore improve efficiency as they are only distributed to clients that explicitly request them.

You can create and send attachments with this sort of code in C#, and very similar in Java:

```csharp
var publisher = new Publisher<MyMessage>(_hydraService);
var message = new MyMessage {<set field values>};

var attStream = new FileStream(filename, FileMode.Open);
var attachments = new List<Attachment> { new StreamAttachment(Path.GetFileName(filename), attStream) };
publisher.Send(message, attachments);

```

The example above uses the `Publisher<T>` class, but every Send method in Hydra has an optional attachments parameter so you are not restricted to this class. Attachments come in three varieties: StreamAttachment, StringAttachment and ByteArrayAttachment, each with an analogous constructor to StreamAttachment.

The generic `Publisher<T>` and `Conversation<T>` classes now return information on attachments along with incoming messages. This means they no longer implement `IObservable<Notification<T>>`, but `IObservable<Notification<AugmentedMessage<T>>>`, where AugmentedMessage has Message and Attachments properties containing the message and its attachments, if any. Note that this is a breaking change from Hydra 2.0.

Fetching attachments uses the IStore.GetAttachment method. Simply pass it an Attachment, and it gives back an AttachmentContent object from which the attachment content can be extracted as a Stream, String, or byte array.

Attachments are not yet released, because CouchDb is missing the ability to post a document and attachments in an atomic action, so that they replicate atomically. Code to fix this is being incorporated, so attachment functionality should be available soon. The Java implementation will also need changes to be made to the Ektorp CouchDb library to take advantage of the new CouchDb functionality, but again I hope this will not take long.

_Hydra Version 3.0_