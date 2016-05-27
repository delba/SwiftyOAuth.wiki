- [`Vimeo.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Vimeo.swift)
- https://developer.vimeo.com/api/authentication

```swift
let vimeo: Provider = .Vimeo(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```


##### Token

```json
{
 "access_token": "TOKEN",
 "token_type": "Bearer",
 "scope": "private interact create edit upload delete public",
 "user": { USER }
}
```

<table class="params">
 <tbody><tr>
 <th>Parameter</th>
 <th>Description</th>
 </tr>
 <tr>
 <td class="param">access_token</td>
 <td>The token you use to make an API request</td>
 </tr>
 <tr>
 <td class="param">token_type</td>
 <td> The type of token (Vimeo only supports Bearer at the moment)</td>
 </tr>
 <tr>
 <td class="param">scope</td>
 <td>The final <a href="#supported-scopes">scopes</a> the token was granted. This list MAY be different from the scopes you requested. This will be the actual permissions the token has been granted.</td>
 </tr>
 <tr>
 <td class="param">user</td>
 <td>This is the full user response for the authenticated user. If you generated your token using the client credentials grant, this value is left out.</td>
 </tr>
 </tbody></table>

##### Scopes

<table class="params">
  <tbody><tr>
 <td class="param">private</td>
 <td>View private videos</td>
 </tr>
  <tr>
 <td class="param">public</td>
 <td>View public videos</td>
 </tr>
  <tr>
 <td class="param">purchased</td>
 <td>View Vimeo On Demand purchase history</td>
 </tr>
  <tr>
 <td class="param">purchase</td>
 <td>Purchase Vimeo On Demand videos</td>
 </tr>
  <tr>
 <td class="param">create</td>
 <td>Create new videos, groups, albums, etc.</td>
 </tr>
  <tr>
 <td class="param">edit</td>
 <td>Edit videos, groups, albums, etc.</td>
 </tr>
  <tr>
 <td class="param">delete</td>
 <td>Delete videos, groups, albums, etc.</td>
 </tr>
  <tr>
 <td class="param">interact</td>
 <td>Interact with a video on behalf of a user, such as liking a video or adding it to your Watch Later list</td>
 </tr>
  <tr>
 <td class="param">upload</td>
 <td>Upload a video</td>
 </tr>
  <tr>
 <td class="param">video_files</td>
 <td>Access additional video files owned by the authenticated user</td>
 </tr>
  </tbody></table>

##### Authorization Request Parameters

<table class="params">
 <tbody><tr>
 <th>Field</th>
  <th>Required</th>
  <th>Description</th>
 </tr>
  <tr>
 <td class="param">response_type</td>
  <td class="reg">Yes</td>
  <td>MUST be set to "code"</td>
 </tr>
  <tr>
 <td class="param">client_id</td>
  <td class="reg">Yes</td>
  <td>Your client identifier</td>
 </tr>
  <tr>
 <td class="param">redirect_uri</td>
  <td class="reg">Yes</td>
  <td>This field is required, and must match one of your application’s redirect URI’s</td>
 </tr>
  <tr>
 <td class="param">scope</td>
  <td class="reg">No</td>
  <td>Defaults to "public" and "private"; this is a space-separated list of <a href="#supported-scopes">scopes</a> you want to access</td>
 </tr>
  <tr>
 <td class="param">state</td>
  <td class="reg">Yes</td>
  <td>A unique value which the client will return alongside access tokens</td>
 </tr>
  </tbody></table>

##### Token Request Parameters

<table class="params">
 <tbody><tr>
 <th>Field</th>
  <th>Required</th>
  <th>Description</th>
 </tr>
  <tr>
 <td class="param">grant_type</td>
  <td class="reg">Yes</td>
  <td>Must be set to "authorization_code"</td>
 </tr>
  <tr>
 <td class="param">code</td>
  <td class="reg">Yes</td>
  <td>The authorization code received from the authorization server</td>
 </tr>
  <tr>
 <td class="param">redirect_uri</td>
  <td class="reg">Yes</td>
  <td>Must match the redirect uri from the previous step</td>
 </tr>
  </tbody></table>