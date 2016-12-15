> ## 🚧 Work-In-Progress 🚧
> **`> 4.0`**
> This document is incomplete, and may reference changes/features that are **not yet available** in a public release.

## Handling Cancellation in Synchronous Procedures

A **synchronous Procedure** performs all of its work in its `execute()` function, and calls `finish()` before returning.

> 💡 Synchronous Procedures are great candidates for the use of occasional `!isCancelled` checks.

For example, take a look at the following example Procedure that generates numbers in the Fibonacci sequence, and provides them one-by-one to a block:

``` swift
// NOTE: Do not use this Procedure. It is not responsive to cancellation.
class FibonacciA: Procedure {
    let count: Int
    let block: ((Int) -> Void)
    init(count: Int = 10, block: @escaping (Int) -> Void) {
        self.count = count
        self.block = block
        super.init()
    }
    override func execute() {
        guard count > 0 else { finish(); return }
        block(0)
        var result = 0
        var prevResult = 1
        for _ in 1..<count {
            let nextResult = prevResult + result
            prevResult = result
            result = nextResult
            block(nextResult)
        }
        finish()
    }
}
```

The `FibonacciA` class can be cancelled, but does not **_respond_** to cancellation. 

If it is cancelled while it is executing, it will continue providing numbers from the Fibonacci sequence until it is complete.

To respond to cancellation, we must modify the loop in the `execute()` function to periodically check `isCancelled` and finish early if needed:

``` swift
class FibonacciB: Procedure {
    let count: Int
    let block: ((Int) -> Void)
    init(count: Int = 10, block: @escaping (Int) -> Void) {
        self.count = count
        self.block = block
        super.init()
    }
    override func execute() {
        guard count > 0 else { finish(); return }
        block(0)
        var result = 0
        var prevResult = 1
        for i in 1..<count {
            if i % 2 == 0 { // no need to check `isCancelled` every time in this loop
                guard !isCancelled else {
                    // handle cancellation by finishing and returning immediately
                    finish()
                    return
                }
            }
            let nextResult = prevResult + result
            prevResult = result
            result = nextResult
            block(nextResult)
        }
        finish()
    }
}
```

The `FibonacciB` Procedure checks whether the Procedure has been canceled every 2 numbers in the sequence and, if so, finishes and returns immediately.

> 💡**NOTE:**
> 
> You may want to throttle how frequently you check `isCancelled`, as each check involves a lock and will thus slightly impact performance.
> 
> This is an important consideration for tight loops - if your loop can churn through 1000 items in 50ms, it probably doesn't make any sense to check `isCancelled` more frequently than every 1000 (or even 10,000) items. Figure out how quickly you want your Procedure to respond to cancellation, and try to calibrate how frequently you check for cancellation to that.

`FibonacciB` is **responsive** to cancellation. You can cancel it at any time, and even if it's currently executing it should quickly respond and finish.