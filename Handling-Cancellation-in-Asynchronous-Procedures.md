![ProcedureKit 4.0+](https://img.shields.io/badge/ProcedureKit-4.0⁺-blue.svg)

An **asynchronous Procedure** may return from its `execute()` function without finishing, and call `finish()` sometime later - often in a completion block in response to another API call.

For example, take a look at this simplified version of [DelayProcedure](https://github.com/ProcedureKit/ProcedureKit/blob/development/Sources/ProcedureKit/Delay.swift#L61) (part of ProcedureKit):

``` swift
// NOTE: Do not use this Procedure. It is not responsive to cancellation.
// ProcedureKit offers a better built-in alternative called "DelayProcedure".
// This is a simplified (and incomplete) example.
class OneMinuteDelayProcedureA: Procedure {
    var timer: DispatchSourceTimer? = nil
    public override func execute() {
        timer = DispatchSource.makeTimerSource(flags: [], queue: DispatchQueue.default)
        timer?.setEventHandler { [weak self] in
            guard let strongSelf = self else { return }
            strongSelf.finish()
        }
        timer?.scheduleOneshot(deadline: .now() + .seconds(60))
        timer?.resume()
    }
}
```

The `OneMinuteDelayProcedureA` procedure waits for 60 seconds, and then finishes. `finish()` is called inside the eventHandler block for the DispatchSourceTimer.

> NOTE: The eventHandler block shows a best-practice of capturing `self` as a `weak` reference.
> It's not necessarily guaranteed that the Procedure will not have been deallocated when the closure is invoked, so it is generally recommend to capture self as `weak` and **not** `unowned`.

The `OneMinuteDelayProcedureA` procedure can be cancelled, but does not **_respond_** to cancellation.

If it is cancelled after it has begun executing, it will only finish when the timer fires.

To respond to cancellation, we need to do two things:
1. Handle the DidCancel event.
2. Cancel the timer and finish.

To handle the DidCancel event in our asynchronous Procedure, we can either override the `procedureDidCancel(withErrors:)` function, or add a DidCancel observer. Below, you'll see an example of the latter:

``` swift
class OneMinuteDelayProcedureB: Procedure {
    var timer: DispatchSourceTimer? = nil
    override init() {
        super.init()
        addDidCancelBlockObserver { procedure, _ in
            procedure.timer?.cancel()
            // since cancelling the timer prevents it from calling its event handler
            // this will prevent the Procedure from finishing
            // thus, we must call finish() after we've cancelled the timer
            // to ensure that the Procedure always finishes
            procedure.finish()
        }
    }
    public override func execute() {
        timer = DispatchSource.makeTimerSource(flags: [], queue: DispatchQueue.default)
        timer?.setEventHandler { [weak self] in
            guard let strongSelf = self else { return }
            strongSelf.finish()
        }
        timer?.scheduleOneshot(deadline: .now() + .seconds(60))
        timer?.resume()
    }
}
```

The `OneMinuteDelayProcedureB` procedure adds a DidCancel observer to handle the cancellation event. In the observer block, it:
1. Cancels the procedure's timer.
2. Explicitly calls `finish()` (since cancelling the timer prevents it from calling its event handler, which is the only place that `finish()` is called).

### DidCancel observers VS overriding procedureDidCancel():

The main differences between these two options are:
- A Procedure can have multiple DidCancel observers.
- DidCancel observers can be added to a specific instance of a Procedure.
- A slight difference in the order they are called. (`procedureDidCancel` is always called before all DidCancel observers)
- Observers cannot be removed / overridden / usurped by a subclass.

You can use a DidCancel observer in essentially all the places that you might use procedureDidCancel(). Most of the built-in Procedure subclasses in the framework use observers.