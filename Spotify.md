- [`Spotify.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Spotify.swift)
- https://developer.spotify.com/web-api/authorization-guide

```swift
let spotify: Provider = .Spotify(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
   "access_token": "NgCXRK...MzYjw",
   "token_type": "Bearer",
   "expires_in": 3600,
   "refresh_token": "NgAagA...Um_SHo"
}
```

##### Scopes

<table id="tablepress-78" class="tablepress table tablepress-id-78">
<thead>
<tr class="row-1 odd">
	<th class="column-1"><div style="min-width:160px">Scope</div></th><th class="column-2">Access permissions sought</th><th class="column-3"><div style="min-width:150px">Prompt shown to user</div></th>
</tr>
</thead>
<tbody class="row-hover">
<tr class="row-2 even">
	<td class="column-1">-</td><td class="column-2">If no scope is specified, access is permitted only to publicly available information: that is, only information normally visible to normal logged-in users of the Spotify desktop, web, and mobile clients (e.g. public playlists).</td><td class="column-3">"Read your publicly available information"</td>
</tr>
<tr class="row-3 odd">
	<td class="column-1">playlist-read-private</td><td class="column-2">Read access to user's private playlists.</td><td class="column-3">"Access your private playlists"</td>
</tr>
<tr class="row-4 even">
	<td class="column-1">playlist-read-collaborative</td><td class="column-2">Include collaborative playlists when requesting a user's playlists.</td><td class="column-3">"Access your collaborative playlists"</td>
</tr>
<tr class="row-5 odd">
	<td class="column-1">playlist-modify-public</td><td class="column-2">Write access to a user's public playlists.</td><td class="column-3">"Manage your public playlists"</td>
</tr>
<tr class="row-6 even">
	<td class="column-1">playlist-modify-private</td><td class="column-2">Write access to a user's private playlists.</td><td class="column-3">"Manage your private playlists"</td>
</tr>
<tr class="row-7 odd">
	<td class="column-1">streaming</td><td class="column-2">Control playback of a Spotify track. This scope is currently only available to Spotify native SDKs (for example, the <a href="https://developer.spotify.com/technologies/spotify-ios-sdk/">iOS SDK</a> and the <a href="https://developer.spotify.com/technologies/spotify-android-sdk/">Android SDK</a>). The user must have a Spotify Premium account.</td><td class="column-3">"Play music and control playback on your other devices"</td>
</tr>
<tr class="row-8 even">
	<td class="column-1">user-follow-modify</td><td class="column-2">Write/delete access to the list of artists and other users that the user follows.</td><td class="column-3">"Manage who you are following"</td>
</tr>
<tr class="row-9 odd">
	<td class="column-1">user-follow-read</td><td class="column-2">Read access to the list of artists and other users that the user follows.</td><td class="column-3">"Access your followers and who you are following"</td>
</tr>
<tr class="row-10 even">
	<td class="column-1">user-library-read</td><td class="column-2">Read access to a user's "Your Music" library.</td><td class="column-3">"Access your saved tracks and albums"</td>
</tr>
<tr class="row-11 odd">
	<td class="column-1">user-library-modify</td><td class="column-2">Write/delete access to a user's "Your Music" library. </td><td class="column-3">"Manage your saved tracks and albums"</td>
</tr>
<tr class="row-12 even">
	<td class="column-1">user-read-private</td><td class="column-2">Read access to user’s subscription details (type of user account).</td><td class="column-3">"Access your subscription details"</td>
</tr>
<tr class="row-13 odd">
	<td class="column-1">user-read-birthdate</td><td class="column-2">Read access to the user's birthdate.</td><td class="column-3">"Receive your birthdate"</td>
</tr>
<tr class="row-14 even">
	<td class="column-1">user-read-email</td><td class="column-2">Read access to user’s email address.</td><td class="column-3">"Get your real email address"</td>
</tr>
<tr class="row-15 odd">
	<td class="column-1">user-top-read</td><td class="column-2">Read access to a user's top artists and tracks</td><td class="column-3">"Read your top artists and tracks"</td>
</tr>
</tbody>
</table>

##### Authorization Request Parameters

<table id="tablepress-64" class="tablepress table tablepress-id-64">
<thead>
<tr class="row-1 odd">
	<th class="column-1">Query&nbsp;parameter <br>
</th><th class="column-2">Value <br>
</th>
</tr>
</thead>
<tbody class="row-hover">
<tr class="row-2 even">
	<td class="column-1">client_id <br>
</td><td class="column-2"><i>Required</i>. The client ID provided to you by Spotify when you register your application. <br>
</td>
</tr>
<tr class="row-3 odd">
	<td class="column-1">response_type <br>
</td><td class="column-2"><i>Required</i>. Set it to <code>code</code>. <br>
</td>
</tr>
<tr class="row-4 even">
	<td class="column-1">redirect_uri <br>
</td><td class="column-2"><i>Required</i>. The URI to redirect to after the user grants/denies permission. This URI needs to have been entered in the Redirect URI whitelist that you specified when you registered your application. The value of <code>redirect_uri</code> here must <i>exactly</i> match one of the values you entered when you registered your application, including upper/lowercase, terminating slashes, etc.<br>
</td>
</tr>
<tr class="row-5 odd">
	<td class="column-1">state <br>
</td><td class="column-2"><i>Optional, but strongly recommended</i>. The state can be useful for correlating requests and responses. Because your <code>redirect_uri</code> can be guessed, using a state value can increase your assurance that an incoming connection is the result of an authentication request. If you generate a random string or encode the hash of some client state (e.g., a cookie) in this state variable, you can validate the response to additionally ensure that the request and response originated in the same browser. This provides protection against attacks such as cross-site request forgery. See <a href="http://tools.ietf.org/html/rfc6749#section-10.12">RFC-6749</a>. <br>
</td>
</tr>
<tr class="row-6 even">
	<td class="column-1">scope <br>
</td><td class="column-2"><i>Optional</i>. A space-separated list of scopes: see <a href="https://developer.spotify.com/spotify-web-api/using-scopes/">Using Scopes</a>. If no scopes are specified, authorization will be granted only to access publicly available information: that is, only information normally visible in the Spotify desktop, web and mobile players. <br>
</td>
</tr>
<tr class="row-7 odd">
	<td class="column-1">show_dialog</td><td class="column-2"><i>Optional</i>. Whether or not to force the user to approve the app again if they’ve already done so. If <code>false</code> (default), a user who has already approved the application may be automatically redirected to the URI specified by <code>redirect_uri</code>. If <code>true</code>, the user will not be automatically redirected and will have to approve the app again.</td>
</tr>
</tbody>
</table>

##### Token Request Parameters

<table id="tablepress-68" class="tablepress table tablepress-id-68">
<thead>
<tr class="row-1 odd">
	<th class="column-1">Request&nbsp;body&nbsp;parameter <br>
</th><th class="column-2">Value <br>
</th>
</tr>
</thead>
<tbody class="row-hover">
<tr class="row-2 even">
	<td class="column-1">grant_type <br>
</td><td class="column-2"><i>Required</i>. As defined in the OAuth 2.0 specification, this field must contain the value  "authorization_code". <br>
</td>
</tr>
<tr class="row-3 odd">
	<td class="column-1">code <br>
</td><td class="column-2"><i>Required</i>. The authorization code returned from the initial request to the Account's <code>/authorize</code> endpoint. <br>
</td>
</tr>
<tr class="row-4 even">
	<td class="column-1">redirect_uri <br>
</td><td class="column-2"><i>Required</i>. This parameter is used for validation only (there is no actual redirection). The value of this parameter must <i>exactly</i> match the value of <code>redirect_uri</code> supplied when requesting the authorization code.<br>
</td>
</tr>
</tbody>
</table>