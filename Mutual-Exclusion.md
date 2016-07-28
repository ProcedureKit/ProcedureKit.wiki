A condition can assert whether its operation should be evaluated with mutual exclusion of other operations. This can be very handy for preventing operations from executing at the same time.

For example, if our application presents a modal alert, by executing this in the context of an operation with a mutually exclusive condition, it will prevent any other modal alert from being presented. Given the nature of event based applications this would otherwise be quite tricky. With Operations this can be done like this:

```swift
let alert = AlertOperation(presentAlertFrom: viewController)
alert.title = NSLocalizedString("Hello World", comment: "Hello World")
queue.addOperation(alert)
```

AlertOperation adds a mutually exclusive condition to itself during its initializer.

If your operation runs in isolation, it might be more beneficial to add it to its own queue which has a `maxConcurrentOperationCount` set to `1`. If your operation runs  as a part of a group of operations (using either `GroupOperation` or simply queuing up multiple operations at the same time), then using mutual exclusion makes more sense.

> Note: mutual exclusion does not stop subsequent operations from running. The operation will run once the mutually exclusive blocking operation in front of it finishes.

## Implementation

To add mutual exclusion to an operation, we attach a `MutuallyExclusive<T>()` condition, like this:

```swift
addCondition(MutuallyExclusive<Foo>)
```

which means that any subsequent operation which is also mutually exclusive with `Foo` will wait until the current one has finished.

### How to choose the mutual exclusion type?

If it is only necessary to restrict the same type of Operation from executing such as the `AlertOperation` example above, use the operation's own class, or parent class, as the type. For example, `AlertOperation` is mutually exclusive for `UIViewController`

```swift
addCondition(MutuallyExclusive<UIViewController>)
```

To share mutual exclusion between a number of different Operations, create an `enum` which will be used to define the mutual exclusion. Name it based on the category of operation, for example

```swift
public enum CoreDataWork { }
```

Then in the operation, add a condition for mutual exclusion:

```swift
addCondition(MutuallyExclusive<CoreDataWork>)
```

To use this mutual exclusion in multiple operations it might be useful to create a typealias for this mutual exclusion:

```swift
public typealias CoreDataExclusive = MutuallyExclusive<CoreDataWork>
```

Add it to your operation like this:

```swift
addCondition(CoreDataExclusive())
```

## Warning

You can cause a deadlock in your program if you add the same exclusion on a group operation and one of it's children.