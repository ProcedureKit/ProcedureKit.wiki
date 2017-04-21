A Procedure can be cancelled on any thread.

With the enhancements in ProcedureKit v4, your DidCancel observers and/or `procedureDidCancel()` override are guaranteed to be called on the Procedure's internal EventQueue.

If any of your Procedure subclass's code does things outside of the `execute()` function or the EventQueue (i.e. on other threads/queues) you may need to consider thread-safety inside your cancellation handler.