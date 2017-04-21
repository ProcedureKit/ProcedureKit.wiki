A Procedure can be cancelled on any thread.

However, with the enhancements in ProcedureKit v4, your DidCancel observers and/or `procedureDidCancel()` override are guaranteed to be called on the Procedure's internal EventQueue.