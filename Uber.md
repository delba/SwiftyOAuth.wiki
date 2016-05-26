- [`Uber.swift`](https://github.com/delba/SwiftyOAuth/blob/master/Source/Providers/Uber.swift)
- https://developer.uber.com/docs/authentication

```swift
let uber: Provider = .Uber(
    clientID: "***",
    clientSecret: "***",
    redirectURL: "foo://callback"
)
```

##### Token

```json
{
    "access_token": "EE1IDxytP04tJ767GbjH7ED9PpGmYvL",
    "token_type": "Bearer",
    "expires_in": 2592000,
    "refresh_token": "Zx8fJ8qdSRRseIVlsGgtgQ4wnZBehr",
    "scope": "profile history"
}
```

##### Scopes

<table>
    <tbody><!-- ngIf: data.data['h-0'] || data.data['h-1'] --><tr ng-if="data.data['h-0'] || data.data['h-1']" class="ng-scope"> <!-- Rough check -->
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><th ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope ng-binding">
        Scope
      </th><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><th ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope ng-binding">
        Description
      </th><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><th ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope ng-binding">
        Type
      </th><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index -->
    </tr><!-- end ngIf: data.data['h-0'] || data.data['h-1'] -->
    <!-- ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>profile</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Access the basic profile information on a user's Uber account including their first name, email address, and profile picture.</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>General</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>history</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Pull trip data including times, product type, and city information of a user's historical pickups and drop-offs.</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>General</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>history_lite</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Same as history but without city information.</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>General</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>places</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Save and retrieve user's favorite places (home and work).</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>General</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>request</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Make requests for Uber rides on behalf of users.</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Privileged</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>request_receipt</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Get receipt details for requests made by application.</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Privileged</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index --><tr ng-repeat="(r, row) in getNumber(data.rows) track by $index" class="ng-scope">
      <!-- ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p><code>all_trips</code></p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Get details of the trip that the user is currently taking, regardless of how it was requested (via the Uber app or a third-party application).</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --><td ng-repeat="(c, col) in getNumber(data.cols) track by $index" class="ng-scope">
        <div marked="data.data[r + '-' + c]" class="ng-isolate-scope"><p>Privileged</p>
</div>
      
    </td><!-- end ngRepeat: (c, col) in getNumber(data.cols) track by $index --></tr><!-- end ngRepeat: (r, row) in getNumber(data.rows) track by $index -->
  </tbody></table>


##### Authorization Request Parameters


<table>
<colgroup>
<col width="37%">
<col width="62%">
</colgroup>
<thead>
<tr class="header">
<th align="left">Parameter</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><code>response_type</code></td>
<td align="left">OAuth 2.0 response type. <code>code</code> is the only acceptable input at this time.</td>
</tr>
<tr class="even">
<td align="left"><code>client_id</code></td>
<td align="left">The client ID of your application.</td>
</tr>
<tr class="odd">
<td align="left"><code>scope</code> (<em>optional</em>)</td>
<td align="left">Space delimited list of grant scopes you would like to have permission to access on behalf of the user. If none are provided the default is the set selected in your application's dashboard. It is invalid to provide no scopes and have none selected in the dashboard.</td>
</tr>
<tr class="even">
<td align="left"><code>state</code> (<em>optional</em>)</td>
<td align="left">State which will be passed back to you to prevent tampering.</td>
</tr>
<tr class="odd">
<td align="left"><code>redirect_uri</code> (<em>optional</em>)</td>
<td align="left">The URI we will redirect back to after an authorization by the resource owner. The base of the URI must match the <code>redirect_uri</code> used during the registration of your application. If none is provided the default is the first redirect URI provided in the application's dashboard.</td>
</tr>
</tbody>
</table>

##### Token Request Parameters

```
curl -F 'client_secret=YOUR_CLIENT_SECRET' \
    -F 'client_id=YOUR_CLIENT_ID' \
    -F 'grant_type=authorization_code' \
    -F 'redirect_uri=YOUR_REDIRECT_URI' \
    -F 'code=AUTHORIZATION_CODE_FROM_STEP_2' \
    https://login.uber.com/oauth/v2/token
```