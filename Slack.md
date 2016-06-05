- [`Slack.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Slack.swift)
- https://api.slack.com/docs/oauth

```swift
let slack: Provider = .Slack(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
    "access_token": "xoxp-23984754863-2348975623103",
    "scope": "read"
}
```

##### Scopes

<table id="scopes" class="table table-bordered full_width">
	<tbody><tr>
		<th>Oauth Scope</th>
		<th>Associated Methods</th>
	</tr>
			<tr>
			<td class="align_top"><code>users:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/bots.info">bots.info</a></li>
									<li><a href="/methods/users.getPresence">users.getPresence</a></li>
									<li><a href="/methods/users.info">users.info</a></li>
									<li><a href="/methods/users.list">users.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>channels:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/channels.archive">channels.archive</a></li>
									<li><a href="/methods/channels.create">channels.create</a></li>
									<li><a href="/methods/channels.invite">channels.invite</a></li>
									<li><a href="/methods/channels.join">channels.join</a></li>
									<li><a href="/methods/channels.kick">channels.kick</a></li>
									<li><a href="/methods/channels.leave">channels.leave</a></li>
									<li><a href="/methods/channels.mark">channels.mark</a></li>
									<li><a href="/methods/channels.rename">channels.rename</a></li>
									<li><a href="/methods/channels.setPurpose">channels.setPurpose</a></li>
									<li><a href="/methods/channels.setTopic">channels.setTopic</a></li>
									<li><a href="/methods/channels.unarchive">channels.unarchive</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>channels:history</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/channels.history">channels.history</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>channels:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/channels.info">channels.info</a></li>
									<li><a href="/methods/channels.list">channels.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>chat:write:bot</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/chat.delete">chat.delete</a></li>
									<li><a href="/methods/chat.postMessage">chat.postMessage</a></li>
									<li><a href="/methods/chat.update">chat.update</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>chat:write:user</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/chat.delete">chat.delete</a></li>
									<li><a href="/methods/chat.meMessage">chat.meMessage</a></li>
									<li><a href="/methods/chat.postMessage">chat.postMessage</a></li>
									<li><a href="/methods/chat.update">chat.update</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>dnd:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/dnd.endDnd">dnd.endDnd</a></li>
									<li><a href="/methods/dnd.endSnooze">dnd.endSnooze</a></li>
									<li><a href="/methods/dnd.setSnooze">dnd.setSnooze</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>dnd:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/dnd.info">dnd.info</a></li>
									<li><a href="/methods/dnd.teamInfo">dnd.teamInfo</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>emoji:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/emoji.list">emoji.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>files:write:user</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/files.comments.add">files.comments.add</a></li>
									<li><a href="/methods/files.comments.delete">files.comments.delete</a></li>
									<li><a href="/methods/files.comments.edit">files.comments.edit</a></li>
									<li><a href="/methods/files.delete">files.delete</a></li>
									<li><a href="/methods/files.revokePublicURL">files.revokePublicURL</a></li>
									<li><a href="/methods/files.sharedPublicURL">files.sharedPublicURL</a></li>
									<li><a href="/methods/files.upload">files.upload</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>files:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/files.info">files.info</a></li>
									<li><a href="/methods/files.list">files.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>groups:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/groups.archive">groups.archive</a></li>
									<li><a href="/methods/groups.close">groups.close</a></li>
									<li><a href="/methods/groups.create">groups.create</a></li>
									<li><a href="/methods/groups.createChild">groups.createChild</a></li>
									<li><a href="/methods/groups.invite">groups.invite</a></li>
									<li><a href="/methods/groups.kick">groups.kick</a></li>
									<li><a href="/methods/groups.leave">groups.leave</a></li>
									<li><a href="/methods/groups.mark">groups.mark</a></li>
									<li><a href="/methods/groups.open">groups.open</a></li>
									<li><a href="/methods/groups.rename">groups.rename</a></li>
									<li><a href="/methods/groups.setPurpose">groups.setPurpose</a></li>
									<li><a href="/methods/groups.setTopic">groups.setTopic</a></li>
									<li><a href="/methods/groups.unarchive">groups.unarchive</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>groups:history</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/groups.history">groups.history</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>groups:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/groups.info">groups.info</a></li>
									<li><a href="/methods/groups.list">groups.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>im:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/im.close">im.close</a></li>
									<li><a href="/methods/im.mark">im.mark</a></li>
									<li><a href="/methods/im.open">im.open</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>im:history</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/im.history">im.history</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>im:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/im.list">im.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>mpim:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/mpim.close">mpim.close</a></li>
									<li><a href="/methods/mpim.mark">mpim.mark</a></li>
									<li><a href="/methods/mpim.open">mpim.open</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>mpim:history</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/mpim.history">mpim.history</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>mpim:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/mpim.list">mpim.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>pins:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/pins.add">pins.add</a></li>
									<li><a href="/methods/pins.remove">pins.remove</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>pins:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/pins.list">pins.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>reactions:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/reactions.add">reactions.add</a></li>
									<li><a href="/methods/reactions.remove">reactions.remove</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>reactions:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/reactions.get">reactions.get</a></li>
									<li><a href="/methods/reactions.list">reactions.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>reminders:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/reminders.add">reminders.add</a></li>
									<li><a href="/methods/reminders.complete">reminders.complete</a></li>
									<li><a href="/methods/reminders.delete">reminders.delete</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>reminders:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/reminders.info">reminders.info</a></li>
									<li><a href="/methods/reminders.list">reminders.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>search:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/search.all">search.all</a></li>
									<li><a href="/methods/search.files">search.files</a></li>
									<li><a href="/methods/search.messages">search.messages</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>stars:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/stars.add">stars.add</a></li>
									<li><a href="/methods/stars.remove">stars.remove</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>stars:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/stars.list">stars.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>team:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/team.info">team.info</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>usergroups:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/usergroups.create">usergroups.create</a></li>
									<li><a href="/methods/usergroups.disable">usergroups.disable</a></li>
									<li><a href="/methods/usergroups.enable">usergroups.enable</a></li>
									<li><a href="/methods/usergroups.update">usergroups.update</a></li>
									<li><a href="/methods/usergroups.users.update">usergroups.users.update</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>usergroups:read</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/usergroups.list">usergroups.list</a></li>
									<li><a href="/methods/usergroups.users.list">usergroups.users.list</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>identity.basic</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/users.identity">users.identity</a></li>
							</ul></td>
		</tr>
			<tr>
			<td class="align_top"><code>users:write</code></td>
			<td><ul class="no_list_style no_left_margin multicolumn_2">
									<li><a href="/methods/users.setActive">users.setActive</a></li>
									<li><a href="/methods/users.setPresence">users.setPresence</a></li>
							</ul></td>
		</tr>
	</tbody></table>

##### Authorization Request Parameters

<ul>
<li><code>client_id</code> - issued when you created your app (required)</li>
<li><code>scope</code> - permissions to request (see below) (required)</li>
<li><code>redirect_uri</code> - URL to redirect back to (see below) (optional)</li>
<li><code>state</code> - unique string to be passed back upon completion (optional)</li>
<li><code>team</code> - Slack team ID to attempt to restrict to (optional)</li>
</ul>

##### Token Request Parameters

<ul>
<li><code>client_id</code> - issued when you created your app (required)</li>
<li><code>client_secret</code> - issued when you created your app (required)</li>
<li><code>code</code> - a temporary authorization code (required)</li>
<li><code>redirect_uri</code>  - must match the originally submitted URI (if one was sent)</li>
</ul>