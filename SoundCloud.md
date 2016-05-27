- [`SoundCloud.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/SoundCloud.swift)
- https://developers.soundcloud.com/docs/api/reference

```swift
let soundcloud: Provider = .SoundCloud(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```


##### Token

```json
{
  "access_token": "04u7h-4cc355-70k3n",
  "scope": "*"
}
```

##### Scopes

```
"*"
```

##### Authorization Request Parameters

<table>
<thead>
<tr>
<td>Parameter</td>
<td>Type</td>
<td>Description</td>
</tr>
</thead>
<tbody>
<tr>
<td>client_id</td>
<td>string</td>
<td>The client id belonging to your application</td>
</tr>
<tr>
<td>redirect_uri</td>
<td>string</td>
<td>The redirect uri you have configured for your application</td>
</tr>
<tr>
<td>response_type</td>
<td>enumeration</td>
<td>(code, token)</td>
</tr>
<tr>
<td>scope</td>
<td>string</td>
<td>'*'</td>
</tr>
<tr>
<td>display</td>
<td>string</td>
<td>Can specify a value of 'popup' for mobile optimized screen</td>
</tr>
<tr>
<td>state</td>
<td>string</td>
<td>Any value included here will be appended to the redirect URI</td>
</tr>
</tbody>
</table>

##### Token Request Parameters

<table>
<thead>
<tr>
<td>Parameter</td>
<td>Type</td>
<td>Description</td>
</tr>
</thead>
<tbody>
<tr>
<td>client_id</td>
<td>string</td>
<td>The client id belonging to your application</td>
</tr>
<tr>
<td>client_secret</td>
<td>string</td>
<td>The client secret belonging to your application</td>
</tr>
<tr>
<td>redirect_uri</td>
<td>string</td>
<td>The redirect uri you have configured for your application</td>
</tr>
<tr>
<td>grant_type</td>
<td>enumeration</td>
<td>(authorization_code, refresh_token, password, client_credentials, oauth1_token)</td>
</tr>
<tr>
<td>code</td>
<td>string</td>
<td>The authorization code obtained when user is sent to <code>redirect_uri</code></td>
</tr>
</tbody>
</table>