DataContractContentSerializer is one of AtomEventStore's [[built-in XML serializers|Built-in XML serializers]]. It's an [Adapter](http://en.wikipedia.org/wiki/Adapter_pattern) of [[IContentSerializer|Writing a custom XML serializer]] over [DataContractSerializer](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractserializer.aspx).

In order to use it, your event types must be annotated with the appropriate Data Contract attributes, such as the [[DataContract]](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractattribute.aspx) attribute.

Additionally, when creating a DataContractContentSerializer instance, you must supply an [[ITypeResolver|Built-in type resolvers]], which enables AtomEventStore to determine the destination type when deserializing XML.

# Example

Consider a simple user sign-up process. A new user wishes to sign up for a service, so first provides a user name, password, and email address. Upon receiving the data, the system sends an email to the user, asking her or him to validate the address.

The events in the system may include:

```C#
[DataContract(Name = "user-created", Namespace = "urn:grean:samples:user-on-boarding")]
public class UserCreated
{
    [DataMember(Name = "user-id")]
    public Guid UserId { get; set; }

    [DataMember(Name = "user-name")]
    public string UserName { get; set; }

    [DataMember(Name = "password")]
    public string Password { get; set; }

    [DataMember(Name = "email")]
    public string Email { get; set; }
}

[DataContract(Name = "email-verified", Namespace = "urn:grean:samples:user-on-boarding")]
public class EmailVerified
{
    [DataMember(Name = "user-id")]
    public Guid UserId { get; set; }

    [DataMember(Name = "email")]
    public string Email { get; set; }
}

[DataContract(Name = "email-changed", Namespace = "urn:grean:samples:user-on-boarding")]
public class EmailChanged
{
    [DataMember(Name = "user-id")]
    public Guid UserId { get; set; }

    [DataMember(Name = "new-email")]
    public string NewEmail { get; set; }
}
```

(All the code in this example is available in the unit test library in the AtomEventStore code base.)

Notice that each of these event classes are annotated with the `[DataContract]` and `[DataMember]` attributes.

In order to create a `DataContractContentSerializer`, you can supply an implementation of `ITypeResolver` that maps the local and namespace names to the event types:

```C#
var serializer =
    new DataContractContentSerializer(
        new TypeResolutionTable(
            new TypeResolutionEntry(
                "urn:grean:samples:user-on-boarding",
                "user-created",
                typeof(UserCreated)),
            new TypeResolutionEntry(
                "urn:grean:samples:user-on-boarding",
                "email-verified",
                typeof(EmailVerified)),
            new TypeResolutionEntry(
                "urn:grean:samples:user-on-boarding",
                "email-changed",
                typeof(EmailChanged))));
```

The `serializer` can now be passed to [[readers|Reading events]] or [[writers|Writing events]] of event streams.