- [`Instagram.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Instagram.swift)
- https://www.instagram.com/developer/authentication/

```swift
// Client-side (implicit) flow
let instagram: Provider = .Instagram(
    clientID: "***",
    redirectURL: "foo://callback"
)

// Server-side (explicit) flow
let instagram: Provider = .Instagram(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
// Client-side (Implicit) flow
http://your-redirect-uri#access_token=ACCESS-TOKEN

// Server-side (Explicit) flow
{
    "access_token": "fb2e77d.47a0479900504cb3ab4a1f626d174d2d",
    "user": {
        "id": "1574083",
        "username": "snoopdogg",
        "full_name": "Snoop Dogg",
        "profile_picture": "..."
    }
}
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

##### Authorization Request Parameters

```
https://api.instagram.com/oauth/authorize/?client_id=CLIENT-ID&amp;redirect_uri=REDIRECT-URI&amp;response_type=code
```

##### Token Request Parameters

<ul>
    <li><strong>client_id</strong>: your client id</li>
    <li><strong>client_secret</strong>: your client secret</li>
    <li><strong>grant_type</strong>: <strong>authorization_code</strong> is currently the only supported value</li>
    <li><strong>redirect_uri</strong>: the redirect_uri you used in the authorization request. Note: this has to be the same value as in the authorization request.</li>
    <li><strong>code</strong>: the exact code you received during the authorization step.</li>
</ul>