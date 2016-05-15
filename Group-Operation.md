`GroupOperation` can be used to execute multiple `NSOperation` instances on a private queue. This is a very powerful class and probably the second most commonly used after `BlockOperation`. Advanced techniques are discussed in the [[Groups]] section, here we will cover the basics.

## Direct Usage

Initialize a `GroupOperation` with an array of `NSOperation` instances. Dependencies set on the operations will also be respected.

```swift
let group = GroupOperation(operations: opOne, opTwo, opThree)
group.addObserver(FinishedObserver { op in
    // the group has finished, meaning all operations have finsihed.
})
queue.addOperation(group)
```

Once the group has started, but has not finished, it is possible to add more operations to the group.

```swift
group.addOperation(opFour)
group.addOperations([opFive, opSix])
```

