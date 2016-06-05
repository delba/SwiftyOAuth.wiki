- [`Strava.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Instagram.swift)
- http://strava.github.io/api/v3/oauth/

```swift
let strava: Provider = .Strava(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

<pre class="codehilite"><code class="language-javascript"><span class="p">{</span>
  <span class="s2">"access_token"</span><span class="o">:</span> <span class="s2">"83ebeabdec09f6670863766f792ead24d61fe3f9"</span><span class="p">,</span>
  <span class="s2">"athlete"</span><span class="o">:</span> <span class="p">{</span>
    <span class="s2">"id"</span><span class="o">:</span> <span class="mi">227615</span><span class="p">,</span>
    <span class="s2">"resource_state"</span><span class="o">:</span> <span class="mi">3</span><span class="p">,</span>
    <span class="s2">"firstname"</span><span class="o">:</span> <span class="s2">"John"</span><span class="p">,</span>
    <span class="s2">"lastname"</span><span class="o">:</span> <span class="s2">"Applestrava"</span><span class="p">,</span>
    <span class="s2">"profile_medium"</span><span class="o">:</span> <span class="s2">"http://pics.com/227615/medium.jpg"</span><span class="p">,</span>
    <span class="s2">"profile"</span><span class="o">:</span> <span class="s2">"http://pics.com/227615/large.jpg"</span><span class="p">,</span>
    <span class="s2">"city"</span><span class="o">:</span> <span class="s2">"San Francisco"</span><span class="p">,</span>
    <span class="s2">"state"</span><span class="o">:</span> <span class="s2">"California"</span><span class="p">,</span>
    <span class="s2">"country"</span><span class="o">:</span> <span class="s2">"United States"</span><span class="p">,</span>
    <span class="s2">"sex"</span><span class="o">:</span> <span class="s2">"M"</span><span class="p">,</span>
    <span class="s2">"friend"</span><span class="o">:</span> <span class="kc">null</span><span class="p">,</span>
    <span class="s2">"follower"</span><span class="o">:</span> <span class="kc">null</span><span class="p">,</span>
    <span class="s2">"premium"</span><span class="o">:</span> <span class="kc">true</span><span class="p">,</span>
    <span class="s2">"created_at"</span><span class="o">:</span> <span class="s2">"2008-01-01T17:44:00Z"</span><span class="p">,</span>
    <span class="s2">"updated_at"</span><span class="o">:</span> <span class="s2">"2013-09-04T20:00:50Z"</span><span class="p">,</span>
    <span class="s2">"follower_count"</span><span class="o">:</span> <span class="mi">273</span><span class="p">,</span>
    <span class="s2">"friend_count"</span><span class="o">:</span> <span class="mi">19</span><span class="p">,</span>
    <span class="s2">"mutual_friend_count"</span><span class="o">:</span> <span class="mi">0</span><span class="p">,</span>
    <span class="s2">"date_preference"</span><span class="o">:</span> <span class="s2">"%m/%d/%Y"</span><span class="p">,</span>
    <span class="s2">"measurement_preference"</span><span class="o">:</span> <span class="s2">"feet"</span><span class="p">,</span>
    <span class="s2">"email"</span><span class="o">:</span> <span class="s2">"john@applestrava.com"</span><span class="p">,</span>
    <span class="s2">"clubs"</span><span class="o">:</span> <span class="p">[</span> <span class="p">],</span>
    <span class="s2">"bikes"</span><span class="o">:</span> <span class="p">[</span> <span class="p">],</span>
    <span class="s2">"shoes"</span><span class="o">:</span> <span class="p">[</span> <span class="p">]</span>
  <span class="p">}</span>
<span class="p">}</span></code></pre>

##### Scopes

comma delimited string of `view_private` and/or `write`, leave blank for read-only permissions.

##### Authorization Request Parameters

<table class="parameters">
      <tbody>
        <tr>
          <td>client_id:</td>
          <td>
<strong>integer</strong> <em>required</em>  <br> application’s ID, obtained during registration</td>
        </tr>
        <tr>
          <td>redirect_uri:</td>
          <td>
<strong>string</strong> <em>required</em>   <br> URL to which the user will be redirected with the authorization code, <strong>must be to the callback domain associated with the application, or its sub-domain,</strong> localhost and 127.0.0.1 are white-listed</td>
        </tr>
        <tr>
          <td>response_type:</td>
          <td>
<strong>string</strong> <em>required</em>   <br> must be ‘code’</td>
        </tr>
        <tr>
          <td>approval_prompt:</td>
          <td>
<strong>string</strong> optional     <br> ‘force’ or ‘auto’, use ‘force’ to always show the authorization prompt even if the user has already authorized the current application, default is ‘auto’</td>
        </tr>
        <tr>
          <td>scope:</td>
          <td>
<strong>string</strong> optional     <br> comma delimited string of ‘view_private’ and/or ‘write’, leave blank for read-only permissions.</td>
        </tr>
        <tr>
          <td>state:</td>
          <td>
<strong>string</strong> optional     <br> returned to your application, useful if the authentication is done from various points in an app</td>
        </tr>
      </tbody>
    </table>

##### Token Request Parameters

<table class="parameters">
      <tbody>
        <tr>
          <td>client_id:</td>
          <td>
<strong>integer</strong> <em>required</em>  <br> application’s ID, obtained during registration</td>
        </tr>
        <tr>
          <td>client_secret:</td>
          <td>
<strong>string</strong> <em>required</em>   <br> application’s secret, obtained during registration</td>
        </tr>
        <tr>
          <td>code:</td>
          <td>
<strong>string</strong> <em>required</em>   <br> authorization code</td>
        </tr>
      </tbody>
    </table>