- [`Meetup.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Meetup.swift)
- http://www.meetup.com/meetup_api/auth/#oauth2

```swift
// Client-side (implicit) flow
let meetup: Provider = .Meetup(
    clientID: "***",
    redirectURL: "foo://callback"
)

// Server-side (explicit) flow
let meetup: Provider = .Meetup(
    clientID: "***",
    clientSecret: "***"
    redirectURL: "foo://callback"
)
```

##### Token

```json
// Client-side (Implicit) flow
http://your-redirect-uri#access_token=ACCESS-TOKEN

// Server-side (Explicit) flow
{
  "access_token":"ACCESS_TOKEN_TO_STORE",
  "token_type":"bearer",
  "expires_in":3600,
  "refresh_token":"TOKEN_USED_TO_REFRESH_AUTHORIZATION"
}
```

##### Scopes

<table>
<thead>
<tr><th>scope</th><th>permission</th></tr>
</thead>
<tbody>
<tr id="ageless_scope"><td>ageless</td><td>Replaces the <strong>one hour</strong> expiry time from oauth2 tokens with a limit of up to <strong>two weeks</strong></td></tr>
<tr id="basic_scope"><td>basic</td><td>Access to basic Meetup group info and creating and editing Events and RSVP's, posting photos in version 2 API's and below</td></tr>
<tr id="event_management_scope">
<td>event_management</td>
<td>Allows the authorized application to create and make modifications to events in your Meetup groups on your behalf</td>
</tr>
<tr id="group_edit_scope">
<td>group_edit</td>
<td>Allows the authorized application to edit the settings of groups you organize on your behalf</td>
</tr>
<tr id="group_content_edit_scope">
<td>group_content_edit</td>
<td>Allows the authorized application to create, modify and delete group content on your behalf</td>
</tr>
<tr id="group_join_scope">
<td>group_join</td>
<td>Allows the authorized application to join new Meetup groups on your behalf</td>
</tr>
<tr id="messaging_scope"><td>messaging</td><td>Enables Member to Member messaging (this is now deprecated)</td></tr>
<tr id="profile_edit_scope">
<td>profile_edit</td>
<td>Allows the authorized application to edit your profile information on your behalf</td>
</tr>
<tr id="reporting_scope"><td>reporting</td><td>Allows the authorized application to block and unblock other members and submit abuse reports on your behalf</td></tr>
<tr id="rsvp_scope"><td>rsvp</td><td>Allows the authorized application to RSVP you to events on your behalf</td></tr>
</tbody>
</table>

##### Authorization Request Parameters

```
// Client-side (implicit) flow
https://secure.meetup.com/oauth2/authorize
   ?client_id=YOUR_CONSUMER_KEY
   &response_type=token
   &redirect_uri=YOUR_CONSUMER_REDIRECT_URI

// Server-side (explicit) flow
https://secure.meetup.com/oauth2/authorize
    ?client_id=YOUR_CONSUMER_KEY
    &response_type=code
    &redirect_uri=YOUR_CONSUMER_REDIRECT_URI
```

##### Token Request Parameters

```
https://secure.meetup.com/oauth2/access?
client_id=YOUR_CONSUMER_KEY
&client_secret=YOUR_CONSUMER_SECRET
&grant_type=authorization_code
&redirect_uri=SAME_REDIRECT_URI_USED_FOR_PREVIOUS_STEP
&code=CODE_YOU_RECEIVED_FROM_THE_AUTHORIZATION_RESPONSE
```