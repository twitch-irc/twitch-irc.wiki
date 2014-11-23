# Work in Progress

Channels serve as the home location for a user's content. Channels have a stream, can run commercials, store videos, display information and status, and have a customized page including banners and backgrounds.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.channels.get.channel](./Twitch-API:-Channels#clientapichannelsgetchannel) | Get channel object |
| [client.api.channels.get.editors](./Twitch-API:-Channels#clientapichannelsgeteditors) | Get channel's list of editors |
| [client.api.channels.get.videos](./Twitch-API:-Channels#clientapichannelsgetvideos) | Get channel's list of videos |
| [client.api.channels.get.follows](./Twitch-API:-Channels#clientapichannelsgetfollows) | Get channel's list of following users |
| [client.api.channels.get.teams](./Twitch-API:-Channels#clientapichannelsgetteams) | Get list of teams channel belongs to |
| [client.api.channels.put.channel](./Twitch-API:-Channels#clientapichannelsputchannel) | Update channel object |
| [client.api.channels.delete.streamkey](./Twitch-API:-Channels#clientapichannelsdeletestreamkey) | Reset channel's stream key |
| [client.api.channels.post.commercial](./Twitch-API:-Channels#clientapichannelspostcommercial) | Start a commercial on channel |

## client.api.channels.get.channel

Returns a channel object of authenticated user. Channel object includes stream key.

*__Authenticated__*, required scope: `channel_read`

### Additionnal Parameters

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
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.get.channel('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "game": "Diablo II: Lord of Destruction",
  "name": "test_user1",
  "stream_key": "live_21229404_abcdefg",
  "created_at": "2011-03-19T15:42:22Z",
  "delay": 0,
  "status": "Cev",
  "updated_at": "2012-03-14T03:30:41Z",
  "teams": [{
    "name": "staff",
    "created_at": "2011-10-25T23:55:47Z",
    "updated_at": "2011-11-14T19:48:21Z",
    "background": null,
    "banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/team-staff-banner_image-1e028d6b6aec8e6a-640x125.jpeg",
    "logo": null,
    "_links": {
      "self": "https://api.twitch.tv/kraken/teams/staff"
    },
    "_id": 10,
    "info": "We save the world..",
    "display_name": "TwitchTV Staff"
  }],
  "_links": {
    "self": "https:/api.twitch.tv/kraken/channels/test_user1",
    "chat":"https:/api.twitch.tv/kraken/chat/test_user1",
    "videos": "https://api.twitch.tv/kraken/channels/test_user1/videos",
    "video_status": "https://api.twitch.tv/kraken/channels/test_user1/video_status",
    "commercial":"https:/api.twitch.tv/kraken/channels/test_user1/commercial"
  },
  "banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_header_image-7d10ec1bfbef2988-640x125.png",
  "video_banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_offline_image-bdcb1260130fa0cb.png",
  "background": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_background_image-eebc4eabf0686bb9.png",
  "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-profile_image-7243b004a2ec3720-300x300.png",
  "id": 21229404,
  "mature": false,
  "login": "test_user1",
  "url": "http://www.twitch.tv/test_user1",
  "email": "test_user1@justin.tv"
}
```

## client.api.channels.get.editors

Returns a list of user objects who are editors of `channel`.

*__Authenticated__*, required scope: `channel_read`

### Additionnal Parameters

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
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.get.editors('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "http://api.twitch.tv/kraken/channels/test_user1/editors"
  },
  "users": [
    {
      "_links": {
        "self": "http://staging.twitch.tv/kraken/users/test_user_editor1"
      },
      "created_at": "2013-02-06T21:21:57Z",
      "name": "test_user_editor1",
      "updated_at": "2013-02-13T20:59:42Z",
      "_id": 40091581,
      "display_name": "test_user_editor1",
      "logo": null,
      "staff": false
    },
    ...
  ]
}
```

## client.api.channels.get.videos

Returns an list of videos ordered by time of creation, starting with the most recent from `channel`.

### Additionnal Parameters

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
        <tr>
            <td><code>broadcasts</code></td>
            <td>optional</td>
            <td>bool</td>
            <td>Returns only broadcasts when <code>true</code>. Otherwise only highlights are returned. Default is <code>false</code>.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.get.videos('vanillatv', 10, 0, false).then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "videos": [
      {
          "title": "ETF2L Week 1: Epsilon vs. Dignitas",
          "recorded_at": "2011-10-02T19:57:06Z",
          "_id": "a296529186",
          "_links": {
              "self": "https://api.twitch.tv/kraken/videos/a296529186",
              "owner": "https://api.twitch.tv/kraken/channels/vanillatv"
          },
          "url": "http://www.twitch.tv/vanillatv/b/296529186",
          "views": 1,
          "preview": "http://static-cdn.jtvnw.net/jtv.thumbs/archive-296529186-320x240.jpg",
          "length": 23,
          "game": "Team Fortress 2",
          "description": null
      },
      {
          "title": "ETF2L Week 1: Epsilon vs. Dignitas",
          "recorded_at": "2011-10-02T19:01:23Z",
          "_id": "a296526250",
          "_links": {
              "self": "https://api.twitch.tv/kraken/videos/a296526250",
              "owner": "https://api.twitch.tv/kraken/channels/vanillatv"
          },
          "url": "http://www.twitch.tv/vanillatv/b/296526250",
          "views": 1,
          "preview": "http://static-cdn.jtvnw.net/jtv.thumbs/archive-296526250-320x240.jpg",
          "length": 1296,
          "game": "Team Fortress 2",
          "description": null
      },
      ...
  ],
  "_links": {
      "self": "https://api.twitch.tv/kraken/channels/vanillatv/videos?limit=10&offset=0",
      "next": "https://api.twitch.tv/kraken/channels/vanillatv/videos?limit=10&offset=10"
  }
}
```

## client.api.channels.get.follows

Returns a list of follow objects.

### Additionnal Parameters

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
client.api.channels.get.follows('test_user1', 25, 0, 'desc').then(function (result) {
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

## client.api.channels.get.teams

Returns a list of team objects `channel` belongs to.

### Additionnal Parameters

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
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.get.teams('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "http://api.twitch.tv/kraken/channels/test_user1/teams"
  },
  "teams": [
    {
      "_links": {
        "self": "https://api.twitch.tv/kraken/teams/staff"
      },
      "_id": 10,
      "name": "staff",
      "info": "We save the world..\n\n\n",
      "display_name": "Twitch Staff",
      "created_at": "2011-10-25T23:55:47Z",
      "updated_at": "2013-05-24T00:17:12Z",
      "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/team-staff-team_logo_image-e26f89ac4f424216-300x300.png",
      "banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/team-staff-banner_image-c81e25b281c06e8f-640x125.png",
      "background": null
    },
    ...
  ]
}
```

## client.api.channels.put.channel

Update channel's status or game.

*__Authenticated__*, required scope: `channel_editor`

### Additionnal Parameters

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
            <td><code>status</code></td>
            <td>optional</td>
            <td>string</td>
            <td>Channel's title.</td>
        </tr>
        <tr>
            <td><code>game</code></td>
            <td>optional</td>
            <td>string</td>
            <td>Game category to be classified as.</td>
        </tr>
        <tr>
            <td><code>delay</code></td>
            <td>optional</td>
            <td>string</td>
            <td>Channel delay in seconds. Requires the channel owner's OAuth token.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
var data = {
    "status": "Playing cool new game!",
    "game": "Diablo",
    "delay": 0
}
client.api.channels.put.channel('test_user1', data).then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "name": "test_user1",
  "game": "Diablo",
  "created_at": "2011-02-24T01:38:43Z",
  "delay": 0,
  "teams": [{
    "name": "staff",
    "created_at": "2011-10-25T23:55:47Z",
    "updated_at": "2011-11-14T19:48:21Z",
    "background": null,
    "banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/team-staff-banner_image-1e028d6b6aec8e6a-640x125.jpeg",
    "logo": null,
    "_links": {
      "self": "https://api.twitch.tv/kraken/teams/staff"
    },
    "_id": 10,
    "info": "We save the world..",
    "display_name": "TwitchTV Staff"
  }],
  "status": "Playing cool new game!",
  "updated_at": "2012-06-18T05:22:53Z",
  "banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_header_image-7d10ec1bfbef2988-640x125.png",
  "video_banner": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_offline_image-bdcb1260130fa0cb.png",
  "background": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-channel_background_image-eebc4eabf0686bb9.png",
  "_links": {
    "self": "https://api.twitch.tv/kraken/channels/test_user1",
    "chat": "https://api.twitch.tv/kraken/chat/test_user1",
    "videos": "https://api.twitch.tv/kraken/channels/test_user1/videos",
    "video_status": "https://api.twitch.tv/kraken/channels/test_user1/video_status",
    "commercial": "https://api.twitch.tv/kraken/channels/test_user1/commercial"
  },
  "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-profile_image-7243b004a2ec3720-300x300.png",
  "_id": 20694610,
  "mature": true,
  "url": "http://www.twitch.tv/test_user1",
  "display_name": "test_user1"
}
```

## client.api.channels.delete.streamkey

Resets channel's stream key.

*__Authenticated__*, required scope: `channel_stream`

### Additionnal Parameters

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
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.delete.streamkey('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

`204` if successful.

## api.channels.post.commercial

Start commercial on channel.

*__Authenticated__*, required scope: `channel_commercial`

### Additionnal Parameters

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
            <td><code>length</code></td>
            <td>optional</td>
            <td>integer</td>
            <td>Length of commercial break in seconds. Default value is 30. Valid values are 30, 60, 90, 120, 150 or 180. You can only trigger a commercial once every 8 minutes.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.channels.post.commercial('test_user1', 30).then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

`204` if successful.

### Errors

`422` if commercial length not allowed.