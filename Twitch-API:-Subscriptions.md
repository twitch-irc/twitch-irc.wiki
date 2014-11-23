# Work in Progress

Users can subscribe to channels.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.subscriptions.get](./Twitch-API:-Subscriptions#clientapisubscriptions) | Get list of users subscribed to channel |
| [client.api.subscriptions.user](./Twitch-API:-Subscriptions#clientapisubscriptionsuser) | Check if channel has user subscribed |
| [client.api.subscriptions.channel](./Twitch-API:-Subscriptions#clientapisubscriptionschannel) | Check if user subscribes to channel |

## client.api.subscriptions.get

Returns a list of subscription objects sorted by subscription relationship creation date which contain users subscribed to `:channel`.

*__Authenticated__*, required scope: `channel_subscriptions`

### Parameters

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Required?</th>
            <th width="50">Type</th>
            <th width=100%>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>channel</code></td>
            <td>required</td>
            <td>string</td>
            <td>Channel name for the request.</td>
        </tr>
        <tr>
            <td><code>limit</code></td>
            <td>optional</td>
            <td>integer</td>
            <td>Maximum number of objects in array. Default is 25. Maximum is 100.</td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>optional</td>
            <td>integer</td>
            <td>Object offset for pagination. Default is 0.</td>
        </tr>
        <tr>
            <td><code>direction</code></td>
            <td>optional</td>
            <td>string</td>
            <td>Creation date sorting direction. Default is <code>asc</code>. Valid values are <code>asc</code> and <code>desc</code>.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.subscriptions.get('test_channel', 25, 0, 'asc').then(function (result) {
    console.log(result);
}, function (err) {
    console.log('Error code '+err);
});
```

### Example Response

```json
{
  "_total": 3,
  "_links": {
    "next": "https://api.twitch.tv/kraken/channels/test_channel/subscriptions?limit=25&offset=25",
    "self": "https://api.twitch.tv/kraken/channels/test_channel/subscriptions?limit=25&offset=0"
  },
  "subscriptions": [
    {
      "_id": "88d4621871b7274c34d5c3eb5dad6780c8533318",
      "user": {
        "_id": 38248673,
        "logo": null,
        "staff": false,
        "created_at": "2012-12-06T00:32:36Z",
        "name": "testuser",
        "updated_at": "2013-02-06T21:27:46Z",
        "display_name": "testuser",
        "_links": {
          "self": "https://api.twitch.tv/kraken/users/testuser"
        }
      },
      "created_at": "2013-02-06T21:33:33Z",
      "_links": {
        "self": "https://api.twitch.tv/kraken/channels/test_channel/subscriptions/testuser"
      }
    },
    ...
  ]
}
```

## client.api.subscriptions.user

Returns a subscription object which includes the user if that user is subscribed. Requires authentication for `channel`.

*__Authenticated__*, required scope: `channel_check_subscription`

### Parameters

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Required?</th>
            <th width="50">Type</th>
            <th width=100%>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>channel</code></td>
            <td>required</td>
            <td>string</td>
            <td>Channel name for the request.</td>
        </tr>
        <tr>
            <td><code>user</code></td>
            <td>required</td>
            <td>string</td>
            <td>User you are searching for.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.subscriptions.user('test_channel', 'testuser').then(function (result) {
    console.log(result);
}, function (err) {
    console.log('Error code '+err);
});
```

### Example Response

If user is subscribed:

```json
{
  "_id": "88d4621871b7274c34d5c3eb5dad6780c8533318",
  "user": {
    "_id": 38248673,
    "logo": null,
    "staff": false,
    "created_at": "2012-12-06T00:32:36Z",
    "name": "testuser",
    "updated_at": "2013-02-06T21:27:46Z",
    "display_name": "testuser",
    "_links": {
      "self": "https://api.twitch.tv/kraken/users/testuser"
    }
  },
  "created_at": "2013-02-06T21:33:33Z",
  "_links": {
    "self": "https://api.twitch.tv/kraken/channels/test_channel/subscriptions/testuser"
  }
}
```

`404` if user is not subscribed.

## client.api.subscriptions.channel

Returns a channel object that user subscribes to. Requires authentication for `channel`.

*__Authenticated__*, required scope: `user_subscriptions`

### Parameters

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Required?</th>
            <th width="50">Type</th>
            <th width=100%>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>channel</code></td>
            <td>required</td>
            <td>string</td>
            <td>Channel name for the request.</td>
        </tr>
        <tr>
            <td><code>target</code></td>
            <td>required</td>
            <td>string</td>
            <td>Channel you want to check subscription.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.subscriptions.channel('test_user', 'test_channel').then(function (result) {
    console.log(result);
}, function (err) {
    console.log('Error code '+err);
});
```

### Example Response

If user is subscribed:

```json
{
    "_links": {
        "self": "https://api.twitch.tv/kraken/users/test_user/subscriptions/test_channel"
    },
    "channel": {
        "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_channel-profile_image-db450d501aa3e884-300x300.jpeg",
        "_links": {
            "subscriptions": "https://api.twitch.tv/kraken/channels/test_channel/subscriptions",
            "commercial": "https://api.twitch.tv/kraken/channels/test_channel/commercial",
            "editors": "https://api.twitch.tv/kraken/channels/test_channel/editors",
            "videos": "https://api.twitch.tv/kraken/channels/test_channel/videos",
            "stream_key": "https://api.twitch.tv/kraken/channels/test_channel/stream_key",
            "follows": "https://api.twitch.tv/kraken/channels/test_channel/follows",
            "teams": "https://api.twitch.tv/kraken/channels/test_channel/teams",
            "self": "https://api.twitch.tv/kraken/channels/test_channel",
            "chat": "https://api.twitch.tv/kraken/chat/test_channel",
            "features": "https://api.twitch.tv/kraken/channels/test_channel/features"
        },
        "updated_at": "2013-07-16T22:58:51Z",
        "background": null,
        "status": "Game Dev Tycoon Time!",
        "game": "Game Dev Tycoon",
        "profile_banner": null,
        "banner": null,
        "display_name": "test_channel",
        "_id": 188563,
        "url": "https://www.twitch.tv/test_channel",
        "video_banner": null,
        "delay": 0,
        "name": "test_channel",
        "mature": true,
        "created_at": "2007-11-29T05:17:53Z"
    },
    "_id": "ba93ea2a1046081cf8621e3811b435c403479aa2",
    "created_at": "2013-07-16T21:46:27Z"
}
```

`404` if user is not subscribed.

`422` if channel has no subscription program.