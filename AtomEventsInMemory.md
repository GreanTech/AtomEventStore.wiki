AtomEventsInMemory is one of AtomEventStore's [[built-in storage options|Built-in storage modes]]. It uses in-memory strings to 'store' Atom Feed documents.

Obviously, using in-memory strings isn't a persistent storage mechanism, so when an `AtomEventsInMemory` instance goes out of scope, all events 'stored' in it are lost. Thus, this implementation is mostly useful for unit testing and prototyping.

Apart from lower latency due to the absence of I/O, AtomEventsInMemory has *similar behaviour* as other implementations of [[IAtomEventStorage|Writing a custom storage implementation]], since AtomEventStore uses the same [[serialization and deserialization mechanism|Writing a custom XML serializer]] as it would for other storage implementations. This makes it well-suited for [GOOS](http://bit.ly/growingoos)-style automated tests.

# Usage

Most other IAtomEventStorage implementations are stateless. AtomEventsInMemory, on the other hand, maintains state in memory (since all it does is to save events in memory). Therefore, its methods are designed to be thread-safe.

Notice that `AtomEventsInMemory` implements `IDisposable`, so when an instance is no longer in use, you should remember to dispose of it.

# Example

In order to use the `AtomEventsInMemory` class, simply create an instance of it:

```C#
using (var storage = new AtomEventsInMemory())
```

Notice that in this example, the `storage` variable is created in a `using` statement, in order to ensure that it's properly disposed of when it goes out of scope.

Since `AtomEventsInMemory` implements [[IAtomEventStorage|Writing a custom storage implementation]], it can be passed to [[writers|Writing events]] and [[readers|Reading events]] of event streams.