The `DelayOperation` inserts a delay (`Delay`) into the queue. It does not perform any *work* itself. It can be created using either a time interval, e.g. delay for 2 seconds, or with a `NSDate` instance which must be in the future.

```swift
let delayInterval = DelayOperation(.By(1))
let delayDate = DelayOperation(.Until(dateInTheFuture))
queue.addOperations(delayInterval, delayDate)
```

Note that the above code is pretty meaningless. `DelayOperation` will only pause a serial queue, and delaying by one second, and then until a date in the future is likely redundant.

Instead, `DelayOperation` is useful for delaying the executing of other operations by adding it as a dependency.

```swift
let delay = DelayOperation(.By(2))
let operation = BlockOperation { print("Hello World!") }
operation.addDependency(delay)
queue.addOperations(delay, operation)
```

`DelayOperation` is most useful as a component inside larger more sophisticated operations. It is integral to `RepeatedOperation` and its subclasses such as `CloudKitOperation`. 