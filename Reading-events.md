You can read events either forwards or backwards. In both cases, reading events is based on the standard `IEnumerable<T>` interface.

Events can be [[written|Writing events]] using the `AtomEventObserver<T>` class. 

# Reading in original order

If you want to read the events in the order they were written, with the oldest event first, you should use the *First-In, First-Out* reader:

```C#
IEnumerable<object> events = new FifoEvents<object>(
    eventStreamId, // a Guid
    storage,       // an IAtomEventStorage object
    serializer);   // an IContentSerializer object
var firstEvent = events.First();
```

It's not necessary to explicitly declare `events` as `IEnumerable<object>`: you can use the `var` keyword as well; this example just uses explicit variable declaration in order to make it clearer what's going on.

# Reading in reverse order

If you want to read the most recent events first, you can use the `LifoEvents<T>` class instead of `FifoEvents<T>`: it provides a *Last-In, First-Out* Iterator over the event stream.

# Filtering, aggregation, and projections

Since both `FifoEvents<T>` and `LifoEvents<T>` implement `IEnumerable<T>`, you can perform *any* filtering, aggregation, and projection operation you're used to be able to do with LINQ. However, be aware that there's no protocol translation going on (`IQueryable<T>` is not in use). All operations on the event stream happen on the Iterator in memory, so if you're not careful, you may inadvertently read the entire event stream into memory from storage.

However, with a bit of care, and judicious selection of `FifoEvents<T>` or `LifoEvents<T>` you can still make your system efficient.

## Interpreting events using an Acyclic Visitor

In object-oriented code with e.g. C#, the simplest (although not the most type-safe) way to interpret event streams is to use the [Acyclic Visitor](http://www.objectmentor.com/resources/articles/acv.pdf) pattern. This enables you to aggregate events into a domain object, using run-time downcasts.

The advantage of this approach is that it's relatively easy to understand and implement. The disadvantage is that it's not type-safe, and, due to downcasting, prone to violate the [Liskov Substitution Principle](http://en.wikipedia.org/wiki/Liskov_substitution_principle).

### Example

Consider a simple user sign-up process. A new user wishes to sign up for a service, so first provides a user name, password, and email address. Upon receiving the data, the system sends an email to the user, asking her or him to validate the address.

The events in the system may include:

- UserCreated
- EmailVerified
- EmailChanged

(All the code in this example is available in the unit test library in the AtomEventStore code base.)

Such events can be [[written|Writing events]] to the underlying storage, and `FifoEvents<T>` can be used to play back the events in the same order they happened. A `User` domain object can interpret such an event stream, aggregating the data into a snapshot of the current state of the user:

```C#
public class User
{
    private readonly Guid id;
    private readonly string name;
    private readonly string password;
    private readonly string email;
    private readonly bool emailVerified;

    public User(
        Guid id,
        string name,
        string password,
        string email,
        bool emailVerified)
    {
        this.id = id;
        this.name = name;
        this.password = password;
        this.email = email;
        this.emailVerified = emailVerified;
    }

    public static User Create(UserCreated @event)
    {
        return new User(
            @event.UserId,
            @event.UserName,
            @event.Password,
            @event.Email,
            false);
    }

    public User Accept(EmailVerified @event)
    {
        return new User(
            this.id,
            this.name,
            this.password,
            this.email,
            true);
    }

    public User Accept(EmailChanged @event)
    {
        return new User(
            this.id,
            this.name,
            this.password,
            @event.NewEmail,
            false);
    }

    private User Accept(object @event)
    {
        var emailChanged = @event as EmailChanged;
        if (emailChanged != null)
            return this.Accept(emailChanged);

        var emailVerified = @event as EmailVerified;
        if (emailVerified != null)
            return this.Accept(emailVerified);

        throw new ArgumentException("Unexpected event type.", "@event");
    }

    public static User Fold(IEnumerable<object> events)
    {
        var first = events.First();
        var rest = events.Skip(1);

        var created = first as UserCreated;
        if (created == null)
            throw new ArgumentException("The first event must be a UserCreated instance.", "events");

        var user = User.Create(created);
        return rest.Aggregate(user, (u, e) => u.Accept(e));
    }

    public static User Fold(params object[] events)
    {
        return User.Fold(events.AsEnumerable());
    }

    public Guid Id
    {
        get { return this.id; }
    }

    public string Name
    {
        get { return this.name; }
    }

    public string Password
    {
        get { return this.password; }
    }

    public string Email
    {
        get { return this.email; }
    }

    public bool EmailVerified
    {
        get { return this.emailVerified; }
    }
}
```

The `User` class understands how to aggregate an event stream into a `User` object, but alternatively, a separate Service could have that responsibility. It would also be possible to create a variation on this implementation that uses mutable state in the `User` class, instead of relying on copying of instances, but conceptually, it would still be the same solution.

The relevant entry points here are the two `Fold` overloads that take a stream of objects as input. Notice that `Fold(IEnumerable<object>)` attempts to downcast the first event to a `UserCreated` instance. In this implementation, this is the only legal way to initiate a new user, but other implementations may have less strict requirements.

The `Fold` method aggregates the rest of the event stream by repeatedly delegating to the `Accept(object)` method, which attempts more downcasts. If none of the downcasts succeed, an exception is thrown.

With this implementation, an event stream can be read and interpreted with AtomEventStore like this:

```C#
var events = new FifoEvents<object>(
    eventStreamId, // a Guid
    storage,       // an IAtomEventStorage object
    serializer);   // an IContentSerializer object
var user = User.Fold(events);
```

Notice that `events` is an instance of `FifoEvents<object>`; although `FifoEvents<T>` is a generic class, the events in this particular even stream share no common type, so the lowest common denominator is `object`. This underlines the lack of type-safety in this particular implementation.

Some people like to let all event classes implement a common `IEvent` interface, but the most common interface definitions are either [Marker Interfaces](http://en.wikipedia.org/wiki/Marker_interface_pattern), or interfaces that look like this:

```C#
public interface IEvent
{
    Guid Id { get; }
}
```

While such a hypothetical `IEvent` interface force all events to have an ID, it doesn't prevent downcasting when interpreting an event stream, so it adds limited value.

While the Acyclic Visitor pattern is easy to get started with, it tends to be brittle because it essentially bypasses the type checking built into languages such as C#. 