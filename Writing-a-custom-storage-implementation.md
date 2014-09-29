AtomEventStore comes with a few [[built-in storage|Built-in storage modes]] implementations, but you can also implement your own storage mechanism to take advantage of whichever technology you need to use. The only requirement is that the storage mechanism must enable you to read and write XML.

# IAtomEventStorage

In order to implement a custom storage for AtomEventStore, you must implement the `IAtomEventStorage` interface, which only defines two methods:

```C#
public interface IAtomEventStorage
{
    XmlReader CreateFeedReaderFor(Uri href);

    XmlWriter CreateFeedWriterFor(AtomFeed atomFeed);
}
```

These methods are simple the *read* and *write* methods for the store.

## Writing XML

When implementing the `CreateFeedWriterFor` method, the implementation is free to choose an appropriate naming or identification scheme that fits the underlying persistence technology. However, it must be able to find the written Atom feed when a client subsequently invokes `CreateFeedReaderFor`.

When the `CreateFeedWriterFor` method is invoked, the `atomFeed` argument contains at least a 'self' link (identified by `IsSelfLink`) identifying the Atom entry. The `Href` value of this link is the value used when `CreateFeedReaderFor` is subsequently invoked to read the Atom feed. In other words, this is the corrolation ID, so a naming or identification scheme must take this into account.

## Reading XML

When implementing the `CreateFeedReaderFor` method, the implementation must attempt to return an `XmlReader` that corresponds to the `href` method argument. If no entry can be found, the method must return an `XmlReader` over an *empty* Atom feed.

One, relatively easy, way to create an `XmlReader` over an empty Atom feed is to invoke `AtomEventStorage.CreateNewFeed(Uri)`.

## Examples

The source code for AtomEventStore contains various implementations of `IAtomEventStorage`, including

- [[AtomEventsInMemory|AtomEventsInMemory]]
- [[AtomEventsInFiles|AtomEventsInFiles]]

These are fully functioning implementations, and not particularly complex, and since they are actual production code, they provide better examples than any toy example that could be provided here.

# IEnumerable

Although not required in order for AtomEventStore to work, implementations are also strongly encouraged to implement `IEnumerable<UuidIri>` if at all possible. This implementatation should enable clients to enumerate all event streams in a given storage implementation, which can sometimes be handy.

## Examples

Again, the source code for AtomEventStore contains living examples of implementing `IEnumerable<UuidIri>`, e.g.

- [[AtomEventsInMemory|AtomEventsInMemory]]
- [[AtomEventsInFiles|AtomEventsInFiles]]

For example, in `AtomEventsInFiles`, the implementation will enumerate the IDs of all the event streams in the file system contained under the root directory.