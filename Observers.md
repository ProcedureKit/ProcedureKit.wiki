When an operation is added to a queue, it moves through its own internal state, as discussed in [[Scheduling]]. Key transitions between these states are referred to as events, and for each event there is a dedicated observer protocol.

Observers are types which conform to these protocols and are attached to the operation. When an event occurs, all the operations which conform to the appropriate protocol are informed.

### "Will" vs. "Did" Observers:

It is important to understand the purpose of both common observer prefixes, and the guarantees that the ProcedureKit framework makes:

- Will(X) observers are called **before an event occurs**.

> Examples:

> All "WillExecute" observers are called before the Procedure's `execute()` function runs.

> All "WillFinish" observers are called before the Procedure's internal state transitions to finished.

- Did(X) observers are called **at some point after an event occurs**.

> Example:

> All "DidExecute" observers are called after the Procedure's `execute()` function returns.

> Since it is possible for the Procedure to finish within the `execute()` function or asynchronously, the relative order of execution for DidExecute observers and DidFinish observers is influenced by **your Procedure and your code**, and is not guaranteed by the framework.

### Observers and Thread-safety:

- Observers may be called on any thread.
- Observers may be called concurrently.

If you register multiple observers (for example: a DidExecute observer and a DidFinish observer) your code should be prepared to handle the possibility of the observers being called simultaneously from different threads.