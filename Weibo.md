- [`Weibo.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Weibo.swift)
- http://open.weibo.com/wiki/2/oauth2/authorize/en http://open.weibo.com/wiki/2/oauth2/access_token/en

```swift
let instagram: Provider = .Weibo(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
       "access_token": "ACCESS_TOKEN",
       "expires_in": 1234,
       "remind_in":"798114",
       "uid":"12341234"
 }
```