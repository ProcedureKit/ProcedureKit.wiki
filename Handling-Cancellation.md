> ## 🚧 Work-In-Progress 🚧
> **`> 4.0`**
> This document is incomplete, and may reference changes/features that are **not yet available** in a public release.

# Handling Cancellation

By default, all Procedures provide a `cancel()` method, which sets `isCancelled` to `true`.

Once cancelled, a Procedure must move to the finished state.

It is the responsibility of the Procedure subclass to cancel its work and move to the finished state as soon as practical, once the Procedure is cancelled. We call handling cancellation and moving to the finished state quickly once cancelled being **responsive to cancellation**. 

Built-in Procedure subclasses in **ProcedureKit** handle responding to cancellation.  Some examples are:

> - **GroupProcedure** = Cancels its children. Finishes after all of its children have finished.
> - **DelayProcedure** = Immediately finishes when cancelled.

If you want your custom Procedure subclasses to respond to cancellation (i.e. finish early when cancelled), you must do some additional work.

## When ProcedureKit handles cancellation for you:
- When using a built-in Procedures in ProcedureKit (such as GroupProcedure or CloudKitProcedure).
- By default, when a custom Procedure subclass is cancelled **before it has begun executing** (i.e. before your `execute()` function is called).

## When you need to handle cancellation:
- When you need to take any additional steps to properly handle cancellation.
- In your custom Procedure subclass: When cancellation occurs during or after your Procedure's `execute()` function is called (i.e. while your Procedure subclass is executing).

## Overview of methods to handle cancellation:

When a Procedure is cancelled, the following order of events occurs:

1. **`procedureWillCancel(withErrors:)`** is called

2. **WillCancel observers** are called

3. **`isCancelled`** is set to **`true`**

4. **`procedureDidCancel(withErrors:)`** is called

5. **DidCancel observers** are called

### You can handle cancellation by any combination of:
1. Checking `isCancelled`.
2. Will/Did Cancel observers.
3. Overriding `procedureWillCancel(withErrors:)` / `procedureDidCancel(withErrors:)`

Generally, the method you choose will be dependent upon the type of Procedure you are writing.

## Next Step:

- Handling Cancellation in Synchronous Procedures
- Handling Cancellation in Asynchronous Procedures