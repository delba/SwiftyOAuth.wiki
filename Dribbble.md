- [`Dribbble.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Dribbble.swift)
- http://developer.dribbble.com/v1/oauth/

```swift
let dribbble: Provider = .Dribbble(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```


##### Token

```json
{
  "access_token" : "29ed478ab86c07f1c069b1af76088f7431396b7c4a2523d06911345da82224a0",
  "token_type" : "bearer",
  "scope" : "public write"
}
```

##### Scopes

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>public</code></td>
      <td>Grants read-only access to public information. <span class="note">This is the default scope if no scope is provided.</span>
</td>
    </tr>
    <tr>
      <td><code>write</code></td>
      <td>Grants write access to user resources, except comments and shots.</td>
    </tr>
    <tr>
      <td><code>comment</code></td>
      <td>Grants full access to create, update, and delete comments.</td>
    </tr>
    <tr>
      <td><code>upload</code></td>
      <td>Grants full access to create, update, and delete shots and attachments.</td>
    </tr>
  </tbody>
</table>

##### Authorization Request Parameters

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>client_id</code></td>
      <td><code>string</code></td>
      <td>
<strong>Required.</strong> The client ID you received from Dribbble when you <a href="https://dribbble.com/account/applications/new">registered</a>.</td>
    </tr>
    <tr>
      <td><code>redirect_uri</code></td>
      <td><code>string</code></td>
      <td>The URL in your application where users will be sent after authorization. See details below about <a href="#redirect-urls">Redirect URLs</a>.</td>
    </tr>
    <tr>
      <td><code>scope</code></td>
      <td><code>string</code></td>
      <td>A space separated list of <a href="#scopes">scopes</a>. If not provided, scope defaults to the <code>public</code> scope for users that don’t have a valid token for the application. For users who do already have a valid token for the application, the user won’t be shown the authorization page with the list of scopes. Instead, this step of the flow will automatically complete with the same scopes that were user last time the user completed the flow.</td>
    </tr>
    <tr>
      <td><code>state</code></td>
      <td><code>string</code></td>
      <td>An unguessable random string. It is used to protect against cross-site request forgery attacks.</td>
    </tr>
  </tbody>
</table>

##### Token Request Parameters

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>client_id</code></td>
      <td><code>string</code></td>
      <td>
<strong>Required.</strong> The client ID you received from Dribbble when you <a href="https://dribbble.com/account/applications/new">registered</a>.</td>
    </tr>
    <tr>
      <td><code>client_secret</code></td>
      <td><code>string</code></td>
      <td>
<strong>Required.</strong> The client secret you received from Dribbble when you <a href="https://dribbble.com/account/applications/new">registered</a>.</td>
    </tr>
    <tr>
      <td><code>code</code></td>
      <td><code>string</code></td>
      <td>
<strong>Required.</strong> The code you received as a response to <a href="#redirect-users-to-request-dribbble-access">Step 1</a>.</td>
    </tr>
    <tr>
      <td><code>redirect_uri</code></td>
      <td><code>string</code></td>
      <td>The URL in your application where users will be sent after authorization. See details below about <a href="#redirect-urls">Redirect URLs</a>.</td>
    </tr>
  </tbody>
</table>