![ProcedureKit 4.0+](https://img.shields.io/badge/ProcedureKit-4.0⁺-blue.svg)

*ProcedureKit* is a framework which provides advanced features to [`Foundation.Operation`](https://developer.apple.com/reference/foundation/operation) and [`Foundation.OperationQueue`](https://developer.apple.com/reference/foundation/operationqueue). 

`Procedure` is a subclass of `Foundation.Operation` and is used to perform *work* on an instance of `ProcedureQueue` which is a subclass of `Foundation.OperationQueue`. `Procedure` itself however is an abstract class and should always be subclassed to perform specialized *work*.

What do we mean by *work*? This can be anything, for example number crunching, data processing, parsing or retrieval, view controller presentation, or just about anything.

## What does the ProcedureKit framework provide?

The framework provides the basic `Procedure` and `ProcedureQueue` types, the former of which will often be subclassed in applications. 

It also has other helper types, which are "building blocks" which when used together with `Procedure ` subclasses allow for advanced usage. On top of this there are a number of feature procedures. These are `Procedure ` subclasses which can be used directly and perform commonly needed functionality, like `UserLocationProcedure`.