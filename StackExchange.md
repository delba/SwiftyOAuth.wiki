- [`StackExchange.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/StackExchange.swift)
- https://api.stackexchange.com/docs/authentication

```swift
// Client-side (Implicit) flow
let stackexchange: Provider = .StackExchange(
    clientID: "***",
    redirectURL: "foo://callback"
)

// Server-side (Explicit) flow
let stackexchange: Provider = .StackExchange(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```


##### Token

```json
// Client-side (Implicit) flow
foo://callback#access_token=ACCESS-TOKEN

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
                <li><b>read_inbox</b> - access a user's global inbox</li>
                <li><b>no_expiry</b> - access_token's with this <code>scope</code> do not expire</li>
                <li><b>write_access</b> - perform write operations as a user <span class="min-version" title="introduced in version 2.1">2.1</span></li>
                <li><b>private_info</b> - access full history of a user's private actions on the site <span class="min-version" title="introduced in version 2.1">2.1</span></li>
            </ul>

##### Authorization Request Parameters

<ul>
                        <li><b>client_id</b></li>
                        <li><b>scope</b> (<a href="#scope">details</a>)</li>
                        <li><b>redirect_uri</b> - must be under an apps registered domain</li>
                        <li><b>state</b> - optional</li>
                    </ul>

##### Token Request Parameters

<ul>
    <li><strong>client_id</strong>: your client id</li>
    <li><strong>client_secret</strong>: your client secret</li>
    <li><strong>grant_type</strong>: <strong>authorization_code</strong> is currently the only supported value</li>
    <li><strong>redirect_uri</strong>: the redirect_uri you used in the authorization request. Note: this has to be the same value as in the authorization request.</li>
    <li><strong>code</strong>: the exact code you received during the authorization step.</li>
</ul>