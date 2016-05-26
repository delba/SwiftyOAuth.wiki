- [`Uber.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Uber.swift)
- https://developer.uber.com/docs/authentication

```swift
let uber: Provider = .Uber(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```