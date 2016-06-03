- [`Foursquare.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Foursquare.swift)
- https://developer.foursquare.com/overview/auth

```swift
// Client-side (implicit) flow
let foursquare: Provider = .Foursquare(
    clientID: "***",
    redirectURL: "foo://callback"
)

// Server-side (explicit) flow
let foursquare: Provider = .Foursquare(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```