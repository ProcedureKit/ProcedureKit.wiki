This document describes the various flavours of the _Operations_ framework.

Note that as of version 3.3.* the standard Cocoapods podspec does not contain and references to CoreLocation, EventKit, PassKit, Photos, CloudKit or HealthKit. If you need to use any of that functionality, use the specific subspec, e.g. to use `UserLocationOperation`:

```ruby
pod 'Operations/+Location`, '~> 3.3'
```

If you are integrating via Carthage, you will likely need to include usage description strings in your Info.plist.

# Submitting with Xcode 7.3.1, for Swift 2.2 and iOS 9

If you have an app which hasn't made the leap to Xcode 8 yet integrate with *Version 3.3.1 or `swift/2.2` branch*. 

# Submitting with Xcode 8, for Swift 2.3 and iOS 10

If you have made the jump to Xcode 8, but are waiting for a Swift 3.0 version of _Operations_ (I'm sorry it's coming!), you can use the `swift/2.3` branch in the meantime.

```ruby
pod 'Operations/+Location`, :git => 'https://github.com/ProcedureKit/ProcedureKit.git' :branch => 'swift/2.3'
```

This will likely get versioned as `3.4` - but I want to check that 3.3 is okay.

# Submitting with Xcode 8, for Swift 3.0 and iOS 10

If you have made it this far, that means you are on the bleeding edge of _ProcedureKit_ development, which is currently unreleased, but available on the `development` branch.

