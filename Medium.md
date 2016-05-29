- [`Medium.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Medium.swift)
- https://github.com/Medium/medium-api-docs#2-authentication

```swift
let medium: Provider = .Medium(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
 "token_type": "Bearer",
 "access_token": {{access_token}},
 "refresh_token": {{refresh_token}},
 "scope": {{scope}},
 "expires_at": {{expires_at}}
}
```

##### Scopes

<table><thead>
<tr>
<th>Scope</th>
<th>Description</th>
<th>Extended</th>
</tr>
</thead><tbody>
<tr>
<td>basicProfile</td>
<td>Grants basic access to a user’s profile (not including their email).</td>
<td>No</td>
</tr>
<tr>
<td>listPublications</td>
<td>Grants the ability to list publications related to the user.</td>
<td>No</td>
</tr>
<tr>
<td>publishPost</td>
<td>Grants the ability to publish a post to the user’s profile.</td>
<td>No</td>
</tr>
<tr>
<td>uploadImage</td>
<td>Grants the ability to upload an image for use within a Medium post.</td>
<td>Yes</td>
</tr>
</tbody></table>

##### Authorization Request Parameters

<table><thead>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required?</th>
<th>Description</th>
</tr>
</thead><tbody>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td>required</td>
<td>The clientId we will supply you that identifies your integration.</td>
</tr>
<tr>
<td><code>scope</code></td>
<td>string</td>
<td>required</td>
<td>The access that your integration is requesting, comma separated. Currently, there are three valid scope values, which are listed below. Most integrations should request <code>basicProfile</code> and <code>publishPost</code></td>
</tr>
<tr>
<td><code>state</code></td>
<td>string</td>
<td>required</td>
<td>Arbitrary text of your choosing, which we will repeat back to you to help you prevent request forgery.</td>
</tr>
<tr>
<td><code>response_type</code></td>
<td>string</td>
<td>required</td>
<td>The field currently has only one valid value, and should be <code>code</code>.</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td>required</td>
<td>The URL where we will send the user after they have completed the login dialog. This must exactly match one of the callback URLs you provided when creating your app. This field should be URL encoded.</td>
</tr>
</tbody></table>

##### Token Request Parameters

<table><thead>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Required?</th>
<th>Description</th>
</tr>
</thead><tbody>
<tr>
<td><code>code</code></td>
<td>string</td>
<td>required</td>
<td>The authorization code you received in the previous step.</td>
</tr>
<tr>
<td><code>client_id</code></td>
<td>string</td>
<td>required</td>
<td>Your integration’s <code>clientId</code></td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td>string</td>
<td>required</td>
<td>Your integration’s <code>clientSecret</code></td>
</tr>
<tr>
<td><code>grant_type</code></td>
<td>string</td>
<td>required</td>
<td>The literal string "authorization_code"</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>string</td>
<td>required</td>
<td>The same redirect_uri you specified when requesting an authorization code.</td>
</tr>
</tbody></table>