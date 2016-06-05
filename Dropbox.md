- [`Dropbox.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Dropbox.swift)
- https://www.dropbox.com/developers/reference/oauth-guide

```swift
let dropbox: Provider = .Dropbox(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
{"access_token": "ABCDEFG", "token_type": "bearer", "uid": "12345"}
```

##### Scopes

##### Authorization Request Parameters

<ul class="parameters"><li><span class="param">response_type</span> <span class="param-info">required</span> The grant type requested, either <code>token</code> or <code>code</code>.</li><li><span class="param">client_id</span> <span class="param-info">required</span> The app's key, found in the <a href="/developers-v1/apps">App Console</a>.</li><li><span class="param">redirect_uri</span> Where to redirect the user after authorization has completed. This must be the exact URI registered in the <a href="/developers-v1/apps">App Console</a>; even 'localhost' must be listed if it is used for testing. A redirect URI is required for a <code>token</code> flow, but optional for <code>code</code>. If the redirect URI is omitted, the <code>code</code> will be presented directly to the user and they will be invited to enter the information in your app.</li><li><span class="param">state</span> Up to 500 bytes of arbitrary data that will be passed back to your redirect URI. This parameter should be used to protect against cross-site request forgery (CSRF). See Sections <a href="http://tools.ietf.org/html/rfc6819#section-4.4.1.8">4.4.1.8</a> and <a href="http://tools.ietf.org/html/rfc6819#section-4.4.2.5">4.4.2.5</a> of the OAuth 2.0 threat model spec.</li><li><span class="param">require_role</span> If specified, the user will be asked to authorize with a particular type of Dropbox account, either <code>work</code> for a Dropbox for Business account or <code>personal</code> for a personal account. Your app should still verify the type of Dropbox account after authorization since the user could modify or remove the <code>require_role</code> parameter.</li><li><span class="param">force_reapprove</span> Whether or not to force the user to approve the app again if they've already done so. If <code>false</code> (default), a user who has already approved the application may be automatically redirected to the URI specified by <code>redirect_uri</code>. If <code>true</code>, the user will not be automatically redirected and will have to approve the app again.</li><li><span class="param">disable_signup</span> When true (default is false) users will not be able to sign up for a Dropbox account via the authorization page. Instead, the authorization page will show a link to the Dropbox iOS app in the App Store. This is only intended for use when necessary for compliance with App Store policies.</li></ul>

##### Token Request Parameters

<ul class="parameters"><li><span class="param">code</span> <span class="param-info">required</span> The code acquired by directing users to <code>/oauth2/authorize?response_type=code</code>.</li><li><span class="param">grant_type</span> <span class="param-info">required</span> The grant type, which must be <code>authorization_code</code>.</li><li><span class="param">client_id</span> If credentials are passed in <code>POST</code> parameters, this parameter should be present and should be the app's key (found in the <a href="/developers-v1/apps">App Console</a>).</li><li><span class="param">client_secret</span> If credentials are passed in <code>POST</code> parameters, this parameter should be present and should be the app's secret.</li><li><span class="param">redirect_uri</span> Only used to validate that it matches the original <code>/oauth2/authorize</code>, not used to redirect again.</li></ul>