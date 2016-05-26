- [`Feedly.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Feedly.swift)
- https://developer.feedly.com/v3/auth/

```swift
let feedly: Provider = .Feedly(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```