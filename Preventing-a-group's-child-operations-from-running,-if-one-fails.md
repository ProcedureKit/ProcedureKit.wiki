This is a bit tricky to explain but is a really common scenario. Lets say that we have Operations A, B and C. We only want to B and C to run after A has completed. All three operations should be logically grouped together.

Clearly we need to set up some dependencies, so that B and C will be in a pending state while A is executing, and will become Ready when A finishes. So lets do that:

```swift
class Group: GroupOperation {
    
    init() {
        let a = OperationA()
        let b = OperationB()
        let c = OperationC()
        b.addDependency(a)
        c.addDependency(a)
        super.init(operations: [a, b, c])
    }
}
```

This will work in the happy path, however, in many situations, we will not want to execute B and C if A "fails". 

_Operations_ interprets any received errors as a failure, and we can easily prevent `b` and `c` from running by adding a condition.

```swift
class Group: GroupOperation {
    
    init() {
        let a = OperationA()
        let b = OperationB()
        let c = OperationC()
        b.addDependency(a)
        c.addDependency(a)

        b.addCondition(NoFailedDependenciesCondition())
        c.addCondition(NoFailedDependenciesCondition())       

        super.init(operations: [a, b, c])
    }
}
```

Now, if `a` fails, `b` and `b` will both be cancelled with a `NoFailedDependenciesCondition.Error`.

If the group should recover from failures in operation `a`, it will require overriding methods in `GroupOperation`, see [[Groups]].
