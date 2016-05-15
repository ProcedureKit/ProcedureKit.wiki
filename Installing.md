Operations is a Swift framework for iOS 8+, Mac OS X 10.10+, watchOS 2+ and tvOS 9+. It has no 3rd party dependencies and builds directly from source.

## Extension API Compatibility

The project contains two Xcode projects, `Operations.xcodeproj` builds frameworks suitable for embedding into an application. `Operations_ExtensionCompatible.xcodeproj` builds extension API compatible frameworks for iOS, tvOS and OS X.

## Importing

All platforms and flavors have the same module name, which can be imported into your Swift code like this:

```swift
import Operations
```

## CocoaPods

Operations is available via [CocoaPods](http://cocoapods.org/pods/Operations). Add the following to your `Podfile`:

```ruby
use_frameworks!

pod 'Operations'
```

By default, CocoaPods will install a framework suitable for usage in an application. If building an app extension, use the Extension subspec like this:

```ruby
use_frameworks!

pod 'Operations/Extension'
```

If your app is health focused, you may find the `HealthCapability` useful. This type imports HealthKit and so is not included by default. It is available via a subspec instead:

```ruby
use_frameworks!

pod 'Operations/+Health'
```

Indeed, there are other sub-specs to make specialised functionality available inside the module. They can be combined by listing the `pod` definitions.

```ruby
use_frameworks!

pod 'Operations/+Health'
pod 'Operations/+AddressBook'
pod 'Operations/+CloudKit'
pod 'Operations/+Photos'
pod 'Operations/+Passbook'
```

## Carthage

Carthage can be used to fetch and download the Operations framework. Add the following to your `Cartfile`:

```
github 'danthorpe/Operations'
```

If you wish to use the standard distribution (i.e. not extension compatible) perform this Carthage command:

```
$ carthage bootstrap
```

which will automatically download the framework binaries.

If you wish to use the extension compatible distribution, perform this Carthage command:

```
$ carthage bootstrap --no-use-binaries --platform Mac,iOS,tvOS
```

which will automatically checkout the repository and build all available targets. This will include the regular binaries first, then the extension compatible ones.

