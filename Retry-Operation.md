`RetryProcedure` is a `RepeatProcedure` subclass which can be used to automatically retry another instance of procedure `T` if the first instance finishes with errors.

In order to use a `RetryProcedure` you at first need a class that implements the IteratorProtocol. This class will generate new procedures for you. If you want each created procedure to have some specific values, then add them to the initializer of your ProcedureGenerator class. In the following example, I did this with the name:
```swift
class ProcedureGenerator: IteratorProtocol {
    private let name: String

    init?(name: String) {
        self.name = name
    }
    
    func next() -> MyProcedure? {
        return MyProcedure(name: name)
    }
    
}
```

When you have the generator class, you can now create a `RetryProcedure` as follows:
```swift
let procedureGenerator = ProcedureGenerator(name: "MyFirstProcedure"
let retryProcedure = RetryProcedure(max: 50, wait: .constant(10), iterator: procedureGenerator, retry: { $1 })
```
Once you add the procedure to the queue, it will execute until `MyFirstProcedure` finishes without error. In `wait` you can specify how long it should wait before triggering the next procedure with the [WaitStrategy](http://procedure.kit.run/development/Enums/WaitStrategy.html).