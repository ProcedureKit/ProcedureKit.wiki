`GatedOperation` is similar to `ComposedOperation` except that it also accepts a `() -> Bool` block. If the block evaluates true, the composed operation will be executed.

This is useful to optionally execute an operation. 

```swift
let operation = GatedOperation(anotherOperation) { return trueOrFalse() }
queue.addOperation(operation)
```