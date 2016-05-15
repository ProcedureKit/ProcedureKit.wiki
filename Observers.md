When an operation is added to a queue, it moves through its own internal state, as discussed in [[Scheduling]]. Key transitions between these states are referred to as events, and for each event there is a dedicated observer protocol.

Observers are types which conform to these protocols and are attached to the operation. When an event occurs, all the operations which conform to the appropriate protocol are informed.
