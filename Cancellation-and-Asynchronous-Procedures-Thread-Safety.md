![ProcedureKit 4.0+](https://img.shields.io/badge/ProcedureKit-4.0⁺-blue.svg)

A Procedure can be cancelled on any thread.

With the enhancements in ProcedureKit v4, your DidCancel observers and/or `procedureDidCancel()` override are guaranteed to be called on the Procedure's internal EventQueue.

If your Procedure subclass does things outside of the `execute()` function or the EventQueue (i.e. on other threads/queues) you may need to consider thread-safety inside your cancellation handler.