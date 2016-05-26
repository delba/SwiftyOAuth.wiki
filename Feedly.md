- [`Feedly.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Feedly.swift)
- https://developer.feedly.com/v3/auth/

```swift
let feedly: Provider = .Feedly(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
  "expires_in": 3920,
  "token_type": "Bearer",
  "id": "c805fcbf-3acf-4302-a97e-d82f9d7c897f",
  "refresh_token": "AQAA7rJ7InAiOjEsImEiOiJmZWVk...",
  "plan": "standard",
  "state": "...",
  "access_token": "AQAAF4iTvPam_M4_dWheV_5NUL8E..."
}
```

##### Scopes

```
https://cloud.feedly.com/subscriptions
```

##### Authorization Request Parameters

<dl>
<dt>response_type</dt>
  <dd>
<strong>string</strong> Indicates the type of token requested. At this time, this field will always have the value <strong>code</strong>
</dd>
  <dt>client_id</dt>
  <dd>
<strong>string</strong> Indicates the client that is making the request. The value passed in this parameter must exactly 
match the value set during the partnership program.</dd>
  <dt>redirect_uri</dt>
  <dd>
<strong>string</strong> Determines where the response is sent. The value of this parameter must exactly match one of the 
values set during the partnership program (including the http or https schemes, case, and trailing ‘/’).
Make sure this parameter is URL-encoded! On sandbox, the default list includes “http://localhost”, “http://localhost:8080”
and “urn:ietf:wg:oauth:2.0:oob”.</dd>
  <dt>scope</dt>
  <dd>
<strong>string</strong> scope=https://cloud.feedly.com/subscriptions</dd>
  <dt>state</dt>
  <dd>
<strong>string</strong> (optional) Indicates any state which may be useful to your application upon receipt of the response. 
The feedly Authorization Server roundtrips this parameter, so your application receives the same value 
it sent. Possible uses include redirecting the user to the correct resource in your site, nonces, and 
cross-site-request-forgery mitigations.
Make sure this parameter is URL-encoded!</dd>
</dl>

##### Token Request Parameters

<dl>
<dt>code</dt>
  <dd>
<strong>string</strong> The  code returned from the previous call</dd>
  <dt>client_id</dt>
  <dd>
<strong>string</strong> The clientId obtained during application registration</dd>
  <dt>client_secret</dt>
  <dd>
<strong>string</strong> The client secret obtained during application registration</dd>
  <dt>redirect_uri</dt>
  <dd>
<strong>string</strong> The URI registered with the application (make sure this parameter is URL-encoded!)</dd>
  <dt>state</dt>
  <dd>
<strong>string</strong> Indicates any state which may be useful to your application upon receipt of the response. 
The feedly Authorization Server roundtrips this parameter, so your application receives the same value 
it sent. Possible uses include redirecting the user to the correct resource in your site, nonces, and 
cross-site-request-forgery mitigations.</dd>
  <dt>grant_type</dt>
  <dd>
<strong>string</strong> authorization_code</dd>
</dl>