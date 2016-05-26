- [`Instagram.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Instagram.swift)
- https://www.instagram.com/developer/authentication/

```swift
let instagram: Provider = .Instagram(
    clientID: "***",
    redirectURL: "foo://callback"
)
```

##### Token

```
http://your-redirect-uri#access_token=ACCESS-TOKEN
```

##### Scopes

<ul>
    <li><strong>basic</strong> - to read a user’s profile info and media</li>
    <li><strong>public_content</strong> - to read any public profile info and media on a user’s behalf</li>
    <li><strong>follower_list</strong> - to read the list of followers and followed-by users</li>
    <li><strong>comments</strong> - to post and delete comments on a user’s behalf</li>
    <li><strong>relationships</strong> - to follow and unfollow accounts on a user’s behalf</li>
    <li><strong>likes</strong> - to like and unlike media on a user’s behalf</li>
    
</ul>