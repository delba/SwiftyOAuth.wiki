- [`Basecamp.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Basecamp.swift)
- https://github.com/basecamp/api/blob/master/sections/authentication.md#oauth-2

```swift
let basecamp: Provider = .Basecamp(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

##### Scopes

##### Authorization Request Parameters

```
https://launchpad.37signals.com/authorization/new?type=web_server&client_id=your-client-id&redirect_uri=your-redirect-uri
```

##### Token Request Parameters

```
POST https://launchpad.37signals.com/authorization/token?type=web_server&client_id=your-client-id&redirect_uri=your-redirect-uri&client_secret=your-client-secret&code=verification-code
```