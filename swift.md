
____

> [!WARNING]
> The snippet below uses Swift 2 syntax (`NSUserDefaults.standardUserDefaults()`),
> superseded since Swift 3 by `UserDefaults.standard.set(_:forKey:)` and
> `UserDefaults.standard.string(forKey:)`.

##### NSUserDefaults
```swift
// to save
var valueToSave = "someValue"
NSUserDefaults.standardUserDefaults().setObject(valueToSave, forKey: "preferenceName")

// to read
if let savedValue = NSUserDefaults.standardUserDefaults().stringForKey("preferenceName") {
  // Do something with savedValue
}
```
