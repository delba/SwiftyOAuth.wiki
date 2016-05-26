- [`GitHub.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/GitHub.swift)
- https://developer.github.com/v3/oauth/

```swift
let github: Provider = .GitHub(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```