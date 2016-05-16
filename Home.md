# Programming Guide

This guide is intended to provide the high level scope and reasoning behind this frameworks classes. *Operations* is a framework of layers, where the lowest level defines base types such as `Operation` and `OperationQueue`. On top of this core foundation, less abstract but very flexible types, such as `BlockOperation`, are defined. Finally at the highest level, specialised final classes such as `CloudKitOperation` are available.

This guide is organised in the same way, explaining each layer as we go, from bottom to top. Lets get started. 

## Getting Started

1. [[What Is Operations?]]
2. [[Installing]]
3. [[MyFirstOperation]]
4. [[Scheduling]]
5. [[Dependencies]]

## Core Library Features

1. [[Observers]]
2. [[Conditions]]
3. [[Logging]]
4. [[Mutual Exclusion]]

## Operations

1. [[Block Operation]]
2. [[Composed Operation]]
3. [[Gated Operation]]
4. [[Delay Operation]]
5. [[Group Operation]]
6. [[URLSessionTask Operation]]
7. [[Reachable Operation]]
8. [[Repeated Operation]]
9. [[Retry Operation]]
10. [[CloudKit Operation]]

## iOS Only Operations
1. [[UI Operation]] 
2. [[Alert Operation]]
3. [[Location Operation(s)]]
4. [[Webpage Operation]]

## Advanced
1. [[Capabilities]]
2. [[Cancellation]]
3. [[Injecting Results]]
4. [[Custom Logging]]
5. [[Groups]]