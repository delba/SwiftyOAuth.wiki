- [`Reddit.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Reddit.swift)
- https://github.com/reddit/reddit/wiki/OAuth2

```swift
// Client-side (implicit) flow
let reddit: Provider = .Reddit(
    clientID: "***",
    redirectURL: "foo://callback"
)

// Server-side (explicit) flow
let reddit: Provider = .Reddit(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

###### Client-side (implicit) flow

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Explanation</th>
</tr>
</thead>
<tbody>
<tr>
<td>access_token</td>
<td>Your access token,</td>
</tr>
<tr>
<td>token_type</td>
<td>The string "bearer"</td>
</tr>
<tr>
<td>expires_in</td>
<td>Seconds until the token expires</td>
</tr>
<tr>
<td>scope</td>
<td>The scope of the token</td>
</tr>
<tr>
<td>state</td>
<td>This value should be the same as the one sent in the initial authorization request, and <strong>your app should verify that it is, in fact, the same</strong>. Your app may also do anything else it wishes with the state info, such as parse a portion of it to determine what action to perform on behalf of the user.</td>
</tr>
</tbody>
</table>

###### Server-side (implicit) flow

```
{
    "access_token": Your access token,
    "token_type": "bearer",
    "expires_in": Unix Epoch Seconds,
    "scope": A scope string,
    "refresh_token": Your refresh token
}
```

##### Scopes

Scope Values: <code>identity</code>, <code>edit</code>, <code>flair</code>, <code>history</code>, <code>modconfig</code>, <code>modflair</code>, <code>modlog</code>, <code>modposts</code>, <code>modwiki</code>,   <code>mysubreddits</code>, <code>privatemessages</code>, <code>read</code>, <code>report</code>, <code>save</code>, <code>submit</code>, <code>subscribe</code>, <code>vote</code>, <code>wikiedit</code>, <code>wikiread</code>.

##### Authorization Request Parameters

###### Client-side (implicit) flow

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>client_id</code></td>
<td>The Client ID generated during app <a href="https://www.reddit.com/prefs/apps">registration</a>
</td>
<td>Tells reddit.com which app is making the request</td>
</tr>
<tr>
<td><code>response_type</code></td>
<td><code>token</code></td>
<td>Must be the string "token".</td>
</tr>
<tr>
<td><code>state</code></td>
<td>A string of your choosing</td>
<td>You should generate a unique, possibly random, string for each authorization request. This value will be returned to you when the user visits your REDIRECT_URI after allowing your app access - you should verify that it matches the one you sent. This ensures that only authorization requests you've started are ones you finish. (You may also use this value to, for example, tell your webserver what action to take after receiving the OAuth2 bearer token)</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>The redirect_uri you have specified during <a href="https://www.reddit.com/prefs/apps">registration</a>
</td>
<td>If this does not match the registered redirect_uri, the authorization request will fail. If authorization succeeds, the user's browser will be instructed to redirect to this location.</td>
</tr>
<tr>
<td><code>scope</code></td>
<td>A space-separated* list of <a href="http://www.reddit.com/dev/api/oauth">scope strings</a>
</td>
<td>All bearer tokens are limited in what functions they may perform. You must explicitly request access to areas of the api, such as private messaging or moderator actions. See our <a href="https://www.reddit.com/dev/api/oauth">automatically generated API docs</a>. Scope Values: <code>identity</code>, <code>edit</code>, <code>flair</code>, <code>history</code>, <code>modconfig</code>, <code>modflair</code>, <code>modlog</code>, <code>modposts</code>, <code>modwiki</code>,   <code>mysubreddits</code>, <code>privatemessages</code>, <code>read</code>, <code>report</code>, <code>save</code>, <code>submit</code>, <code>subscribe</code>, <code>vote</code>, <code>wikiedit</code>, <code>wikiread</code>.</td>
</tr>
</tbody>
</table>

###### Server-side (explicit) flow

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>client_id</code></td>
<td>The Client ID generated during app <a href="https://www.reddit.com/prefs/apps">registration</a>
</td>
<td>Tells reddit.com which app is making the request</td>
</tr>
<tr>
<td><code>response_type</code></td>
<td><code>code</code></td>
<td>Must be the string "code". For implicit grants, see below.</td>
</tr>
<tr>
<td><code>state</code></td>
<td>A string of your choosing</td>
<td>You should generate a unique, possibly random, string for each authorization request. This value will be returned to you when the user visits your REDIRECT_URI after allowing your app access - you should verify that it matches the one you sent. This ensures that only authorization requests you've started are ones you finish. (You may also use this value to, for example, tell your webserver what action to take after receiving the OAuth2 bearer token)</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>The redirect_uri you have specified during <a href="https://www.reddit.com/prefs/apps">registration</a>
</td>
<td>If this does not match the registered redirect_uri, the authorization request will fail. If authorization succeeds, the user's browser will be instructed to redirect to this location.</td>
</tr>
<tr>
<td><code>duration</code></td>
<td>Either <code>temporary</code> or <code>permanent</code>
</td>
<td>Indicates whether or not your app needs a permanent token. All bearer tokens expire after 1 hour. If you indicate you need <code>permanent</code> access to a user's account, you will additionally receive a <code>refresh_token</code> when acquiring the bearer token. You may use the <code>refresh_token</code> to acquire a new bearer token after your current token expires. Choose <code>temporary</code> if you're completing a one-time request for the user (such as analyzing their recent comments); choose <code>permanent</code> if you will be performing ongoing tasks for the user, such as notifying them whenever they receive a private message. <strong>The implicit grant flow does not allow permanent tokens.</strong>
</td>
</tr>
<tr>
<td><code>scope</code></td>
<td>A space-separated* list of <a href="http://www.reddit.com/dev/api/oauth">scope strings</a>
</td>
<td>All bearer tokens are limited in what functions they may perform. You must explicitly request access to areas of the api, such as private messaging or moderator actions. See our <a href="https://www.reddit.com/dev/api/oauth">automatically generated API docs</a>. Scope Values: <code>identity</code>, <code>edit</code>, <code>flair</code>, <code>history</code>, <code>modconfig</code>, <code>modflair</code>, <code>modlog</code>, <code>modposts</code>, <code>modwiki</code>,   <code>mysubreddits</code>, <code>privatemessages</code>, <code>read</code>, <code>report</code>, <code>save</code>, <code>submit</code>, <code>subscribe</code>, <code>vote</code>, <code>wikiedit</code>, <code>wikiread</code>.</td>
</tr>
</tbody>
</table>

##### Token Request Parameters

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Values</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>grant_type</code></td>
<td><code>authorization_code</code></td>
<td>Indicates that you're using the "standard" code based flow. Other values not relevant to this flow are <code>refresh_token</code> (for renewing an access token) and <code>password</code> (for script apps only)</td>
</tr>
<tr>
<td><code>code</code></td>
<td>A string</td>
<td>The <code>code</code> your app retrieved above</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td>The redirect_uri registered to your app</td>
<td>Yes, you need it here again, and yes, it must match exactly.</td>
</tr>
</tbody>
</table>