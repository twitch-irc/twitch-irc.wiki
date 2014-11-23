# Work in Progress

Status of follow relationships between users and channels.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.follows.get.follows](./Twitch-API:-Follows#clientapifollowsgetfollows) | Get channel's list of following users |
| [client.api.follows.get.followers](./Twitch-API:-Follows#clientapifollowsgetfollowers) | Get a user's list of followed channels |
| [client.api.follows.get.following](./Twitch-API:-Follows#clientapifollowsgetfollowing) | Get status of follow relationship between user and target channel  |
| [client.api.follows.get.streams](./Twitch-API:-Follows#clientapifollowsgetstreams) | Get a list of streams user is following |
| [client.api.follows.get.videos](./Twitch-API:-Follows#clientapifollowsgetvideos) | Get list of videos belonging to channels user is following |
| [client.api.follows.put.follows](./Twitch-API:-Follows#clientapifollowsputfollows) | Follow a channel |
| [client.api.follows.delete.follows](./Twitch-API:-Follows#clientapifollowsdeletefollows) | Unfollow a channel |

## client.api.follows.get.follows

Returns a list of follows objects.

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
            <td>Sorting direction. Default is <code>desc</code>. Valid values are <code>asc</code> and <code>desc</code>.</td>
        </tr>
        <tr>
            <td><code>sortby</code></td>
            <td>optional</td>
            <td>string</td>
            <td>Sort key. Default is <code>created_at</code>. Valid values are <code>created_at</code> and <code>last_broadcast</code>.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.get.follows('test_user1', 25, 0, 'desc', 'created_at').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "next": "https://api.twitch.tv/kraken/users/test_user1/follows/channels?direction=DESC&limit=25&offset=25",
    "self": "https://api.twitch.tv/kraken/users/test_user1/follows/channels?direction=DESC&limit=25&offset=0"
  },
  "follows": [
    {
      "created_at": "2013-06-02T09:38:45Z",
      "_links": {
        "self": "https://api.twitch.tv/kraken/users/test_user1/follows/channels/test_channel"
      },
      "channel": {
        "banner": null,
        "_id": 1,
        "url": "http://www.twitch.tv/test_channel",
        "mature": null,
        "teams": [

        ],
        "status": null,
        "logo": null,
        "name": "test_channel",
        "video_banner": null,
        "display_name": "test_channel",
        "created_at": "2007-05-22T10:37:47Z",
        "delay": 0,
        "game": null,
        "_links": {
          "stream_key": "https://api.twitch.tv/kraken/channels/test_channel/stream_key",
          "self": "https://api.twitch.tv/kraken/channels/test_channel",
          "videos": "https://api.twitch.tv/kraken/channels/test_channel/videos",
          "commercial": "https://api.twitch.tv/kraken/channels/test_channel/commercial",
          "chat": "https://api.twitch.tv/kraken/chat/test_channel",
          "features": "https://api.twitch.tv/kraken/channels/test_channel/features"
        },
        "updated_at": "2008-02-12T06:04:29Z",
        "background": null
      }
    },
    ...
  ]
}
```

### Errors

`404` if `channel` does not exist.

## client.api.follows.get.followers

Returns a list of follow objects.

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
            <td>Creation date sorting direction. Default is <code>desc</code>. Valid values are <code>asc</code> and <code>desc</code>.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.get.followers('test_user1', 25, 0, 'desc').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_total": 1234,
  "_links": {
    "next": "https://api.twitch.tv/kraken/channels/test_user1/follows?direction=DESC&limit=25&offset=25",
    "self": "https://api.twitch.tv/kraken/channels/test_user1/follows?direction=DESC&limit=25&offset=0"
  },
  "follows": [
    {
      "created_at": "2013-06-02T09:38:45Z",
      "_links": {
        "self": "https://api.twitch.tv/kraken/users/test_user2/follows/channels/test_user1"
      },
      "user": {
        "_links": {
          "self": "https://api.twitch.tv/kraken/users/test_user2"
        },
        "staff": false,
        "logo": null,
        "display_name": "test_user2",
        "created_at": "2013-02-06T21:21:57Z",
        "updated_at": "2013-02-13T20:59:42Z",
        "_id": 40091581,
        "name": "test_user2"
      }
    },
    ...
  ]
}
```

## client.api.follows.get.following

Returns `404` if `channel` is not following `target`. Returns a follow object otherwise.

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
            <td>Channel you want to unblock.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.get.following('test_user1', 'test_channel').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

`404` if channel is not following target.

Otherwise,

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/users/test_user1/follows/channels/test_channel"
  },
  "channel": {
    "name": "test_channel",
    "game": null,
    "created_at": "2011-05-01T14:50:12Z",
    "teams": [],
    "background": null,
    "updated_at": "2012-10-13T18:18:43Z",
    "banner": null,
    "delay": 0,
    "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_channel-profile_image-9bd02ad8f4f5bc97-300x300.jpeg",
    "url": "http://www.twitch.tv/test_channel",
    "_links": {
      "stream_key": "https://api.twitch.tv/kraken/channels/test_channel/stream_key",
      "self": "https://api.twitch.tv/kraken/channels/test_channel",
      "chat": "https://api.twitch.tv/kraken/chat/test_channel",
      "commercial": "https://api.twitch.tv/kraken/channels/test_channel/commercial",
      "videos": "https://api.twitch.tv/kraken/channels/test_channel/videos",
      "features": "https://api.twitch.tv/kraken/channels/test_channel/features"
    },
    "_id": 22125774,
    "mature": true,
    "video_banner": null,
    "display_name": "test_channel",
    "status": "Not Live"
  }
}
```

## client.api.follows.get.streams

Returns a list of stream objects that the authenticated user is following.

*__Authenticated__*, required scope: `user_read`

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
            <td><code>hls</code></td>
            <td>optional</td>
            <td>bool</td>
            <td>If set to true, only returns game objects with streams using HLS.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.get.streams('test_user1', 25, 0, false).then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/streams/followed?limit=25&offset=0",
    "next": "https://api.twitch.tv/kraken/streams/followed?limit=25&offset=25"
  },
  "_total": 123,
  "streams": [...]
}
```

## client.api.follows.get.videos

Returns a list of video objects from channels that the authenticated user is following.

*__Authenticated__*, required scope: `user_read`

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
            <td>Maximum number of objects in array. Default is 10. Maximum is 100.</td>
        </tr>
        <tr>
            <td><code>offset</code></td>
            <td>optional</td>
            <td>integer</td>
            <td>Object offset for pagination. Default is 0.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.get.videos('test_user1', 25, 0).then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/videos/followed?limit=10&offset=0",
    "next": "https://api.twitch.tv/kraken/videos/followed?limit=10&offset=25"
  },
  "videos": [...]
}
```

## client.api.follows.put.follows

Adds `target` to `channel`'s followers. `channel` is the authenticated user's name and `target` is the name of the channel to be followed.

*__Authenticated__*, required scope: `user_follows_edit`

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
            <td>Channel you want to follow.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.follows.put.follows('test_user1', 'test_channel').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/users/test_user1/follows/channels/test_channel"
  },
  "channel": {
    "name": "test_channel",
    "game": null,
    "created_at": "2011-05-01T14:50:12Z",
    "teams": [],
    "background": null,
    "updated_at": "2012-10-13T18:18:43Z",
    "delay": 0,
    "banner": null,
    "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_channel-profile_image-9bd02ad8f4f5bc97-300x300.jpeg",
    "_links": {
      "stream_key": "https://api.twitch.tv/kraken/channels/test_channel/stream_key",
      "self": "https://api.twitch.tv/kraken/channels/test_channel",
      "chat": "https://api.twitch.tv/kraken/chat/test_channel",
      "commercial": "https://api.twitch.tv/kraken/channels/test_channel/commercial",
      "videos": "https://api.twitch.tv/kraken/channels/test_channel/videos",
      "features": "https://api.twitch.tv/kraken/channels/test_channel/features"
    },
    "url": "http://www.twitch.tv/test_channel",
    "_id": 22125774,
    "mature": true,
    "video_banner": null,
    "display_name": "test_channel",
    "status": "Not Live"
  }
}
```

### Errors

`422` if update fails.

## client.api.follows.delete.follows

Removes `target` from `channel`'s followers. `channel` is the authenticated user's name and `target` is the name of the channel to be unfollowed.

*__Authenticated__*, required scope: `user_follows_edit`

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
            <td>Channel you want to remove.</td>
        </tr>
    </tbody>
</table>

### Example 

```javascript
client.api.follows.delete.follows('test_user1', 'test_channel').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

`204` if successful.

### Errors

`422` if delete fails.