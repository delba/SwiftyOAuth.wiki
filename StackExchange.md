- [`StackExchange.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/StackExchange.swift)
- https://api.stackexchange.com/docs/authentication

```swift
let stackexchange: Provider = .StackExchange(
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