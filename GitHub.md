- [`GitHub.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/GitHub.swift)
- https://developer.github.com/v3/oauth/

```swift
let github: Provider = .GitHub(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```

##### Token

```json
{"access_token":"e72e16c7e42f292c6912e7710c838347ae178b4a", "scope":"repo,gist", "token_type":"bearer"}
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
<td><code>(no scope)</code></td>
<td>Grants read-only access to public information (includes public user profile info, public repository info, and gists)</td>
</tr>
<tr>
<td><code>user</code></td>
<td>Grants read/write access to profile info only.  Note that this scope includes <code>user:email</code> and <code>user:follow</code>.</td>
</tr>
<tr>
<td><code>user:email</code></td>
<td>Grants read access to a user's email addresses.</td>
</tr>
<tr>
<td><code>user:follow</code></td>
<td>Grants access to follow or unfollow other users.</td>
</tr>
<tr>
<td><code>public_repo</code></td>
<td>Grants read/write access to code, commit statuses, collaborators, and deployment statuses for public repositories and organizations. Also required for starring public repositories.</td>
</tr>
<tr>
<td><code>repo</code></td>
<td>Grants read/write access to code, commit statuses, collaborators, and deployment statuses for public and private repositories and organizations.</td>
</tr>
<tr>
<td><code>repo_deployment</code></td>
<td>Grants access to <a href="/v3/repos/deployments">deployment statuses</a> for public and private repositories. This scope is only necessary to grant other users or services access to deployment statuses, <em>without</em> granting access to the code.</td>
</tr>
<tr>
<td><code>repo:status</code></td>
<td>Grants read/write access to public and private repository commit statuses. This scope is only necessary to grant other users or services access to private repository commit statuses <em>without</em> granting access to the code.</td>
</tr>
<tr>
<td><code>delete_repo</code></td>
<td>Grants access to delete adminable repositories.</td>
</tr>
<tr>
<td><code>notifications</code></td>
<td>Grants read access to a user's notifications. <code>repo</code> also provides this access.</td>
</tr>
<tr>
<td><code>gist</code></td>
<td>Grants write access to gists.</td>
</tr>
<tr>
<td><code>read:repo_hook</code></td>
<td>Grants read and ping access to hooks in public or private repositories.</td>
</tr>
<tr>
<td><code>write:repo_hook</code></td>
<td>Grants read, write, and ping access to hooks in public or private repositories.</td>
</tr>
<tr>
<td><code>admin:repo_hook</code></td>
<td>Grants read, write, ping, and delete access to hooks in public or private repositories.</td>
</tr>
<tr>
<td><code>admin:org_hook</code></td>
<td>Grants read, write, ping, and delete access to organization hooks. <strong>Note:</strong> OAuth tokens will only be able to perform these actions on organization hooks which were created by the OAuth application. Personal access tokens will only be able to perform these actions on organization hooks created by a user.</td>
</tr>
<tr>
<td><code>read:org</code></td>
<td>Read-only access to organization, teams, and membership.</td>
</tr>
<tr>
<td><code>write:org</code></td>
<td>Publicize and unpublicize organization membership.</td>
</tr>
<tr>
<td><code>admin:org</code></td>
<td>Fully manage organization, teams, and memberships.</td>
</tr>
<tr>
<td><code>read:public_key</code></td>
<td>List and view details for public keys.</td>
</tr>
<tr>
<td><code>write:public_key</code></td>
<td>Create, list, and view details for public keys.</td>
</tr>
<tr>
<td><code>admin:public_key</code></td>
<td>Fully manage public keys.</td>
</tr>
<tr>
<td><code>read:gpg_key</code></td>
<td>List and view details for GPG keys.</td>
</tr>
<tr>
<td><code>write:gpg_key</code></td>
<td>Create, list, and view details for GPG keys.</td>
</tr>
<tr>
<td><code>admin:gpg_key</code></td>
<td>Fully manage GPG keys.</td>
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
<strong>Required</strong>. The client ID you received from GitHub when you <a href="https://github.com/settings/applications/new">registered</a>.</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td><code>string</code></td>
<td>The URL in your app where users will be sent after authorization. See details below about <a href="#redirect-urls">redirect urls</a>.</td>
</tr>
<tr>
<td><code>scope</code></td>
<td><code>string</code></td>
<td>A space delimited list of <a href="#scopes">scopes</a>. If not provided, <code>scope</code> defaults to an empty list of scopes for users that don't have a valid token for the app. For users who do already have a valid token for the app, the user won't be shown the OAuth authorization page with the list of scopes. Instead, this step of the flow will automatically complete with the same scopes that were used last time the user completed the flow.</td>
</tr>
<tr>
<td><code>state</code></td>
<td><code>string</code></td>
<td>An unguessable random string. It is used to protect against cross-site request forgery attacks.</td>
</tr>
<tr>
<td><code>allow_signup</code></td>
<td><code>string</code></td>
<td>Whether or not unauthenticated users will be offered an option to sign up for GitHub during the OAuth flow. The default is <code>true</code>. Use <code>false</code> in the case that a policy prohibits signups.</td>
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
<strong>Required</strong>. The client ID you received from GitHub when you <a href="https://github.com/settings/applications/new">registered</a>.</td>
</tr>
<tr>
<td><code>client_secret</code></td>
<td><code>string</code></td>
<td>
<strong>Required</strong>. The client secret you received from GitHub when you <a href="https://github.com/settings/applications/new">registered</a>.</td>
</tr>
<tr>
<td><code>code</code></td>
<td><code>string</code></td>
<td>
<strong>Required</strong>. The code you received as a response to <a href="#1-redirect-users-to-request-github-access">Step 1</a>.</td>
</tr>
<tr>
<td><code>redirect_uri</code></td>
<td><code>string</code></td>
<td>The URL in your app where users will be sent after authorization. See details below about <a href="#redirect-urls">redirect urls</a>.</td>
</tr>
<tr>
<td><code>state</code></td>
<td><code>string</code></td>
<td>The unguessable random string you optionally provided in <a href="#1-redirect-users-to-request-github-access">Step 1</a>.</td>
</tr>
</tbody>
</table>