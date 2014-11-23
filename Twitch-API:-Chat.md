# Work in Progress

Chat is where Twitch users can interact with each other while watching a stream.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.chat.badges](./Twitch-API:-Chat#clientapichatbadges) | Get list of every badges for a chat |
| [client.api.chat.chatters](./Twitch-API:-Chat#clientapichatchatters) | Get list of users logged into chat |
| [client.api.chat.emoticons](./Twitch-API:-Chat#clientapichatemoticons) | Get list of every emoticon object |
| [client.api.chat.endpoints](./Twitch-API:-Chat#clientapichatendpoints) | Get links object to other chat endpoints |

## client.api.chat.badges

Returns a list of all badges for a chat.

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
    </tbody>
</table>

### Example Request

```javascript
client.api.chat.badges('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{  
   "admin":{  
      "alpha":"http://chat-badges.s3.amazonaws.com/admin-alpha.png",
      "image":"http://chat-badges.s3.amazonaws.com/admin.png",
      "svg":"http://chat-badges.s3.amazonaws.com/admin.svg"
   },
   "broadcaster":{  
      "alpha":"http://chat-badges.s3.amazonaws.com/broadcaster-alpha.png",
      "image":"http://chat-badges.s3.amazonaws.com/broadcaster.png",
      "svg":"http://chat-badges.s3.amazonaws.com/broadcaster.svg"
   },
   "mod":{  
      "alpha":"http://chat-badges.s3.amazonaws.com/mod-alpha.png",
      "image":"http://chat-badges.s3.amazonaws.com/mod.png",
      "svg":"http://chat-badges.s3.amazonaws.com/mod.svg"
   },
   "staff":{  
      "alpha":"http://chat-badges.s3.amazonaws.com/staff-alpha.png",
      "image":"http://chat-badges.s3.amazonaws.com/staff.png",
      "svg":"http://chat-badges.s3.amazonaws.com/staff.svg"
   },
   "turbo":{  
      "alpha":"http://chat-badges.s3.amazonaws.com/turbo-alpha.png",
      "image":"http://chat-badges.s3.amazonaws.com/turbo.png",
      "svg":"http://chat-badges.s3.amazonaws.com/turbo.svg"
   },
   "subscriber":null,
   "_links":{  
      "self":"https://api.twitch.tv/kraken/chat/test_user1/badges"
   }
}
```

## client.api.chat.chatters

Returns a list of users logged into chat.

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
    </tbody>
</table>

### Example Request

```javascript
client.api.chat.chatters('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {},
  "chatter_count": 5,
  "chatters": {
    "moderators": [
      "schmoopiie",
      "schmoobot"
    ],
    "staff": [],
    "admins": [],
    "viewers": [
      "rafaelmolamazo",
      "thaija2000",
      "kthuehue"
    ]
  }
}
```

## client.api.chat.emoticons

Returns a list of all emoticon objects for Twitch.

### Example Request

```javascript
client.api.chat.emoticons().then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/chat/emoticons"
  }
  "emoticons": [
    {
      "regex": "\:-?\(",
      "images": [
        {
          "emoticon_set": null,
          "height": 18,
          "width": 24,
          "url": "http://static-cdn.jtvnw.net/jtv_user_pictures/chansub-global-emoticon-d570c4b3b8d8fc4d-24x18.png"
        },
        {
          "emoticon_set": 33,
          "height": 18,
          "width": 21,
          "url": "http://static-cdn.jtvnw.net/jtv_user_pictures/chansub-global-emoticon-c41c5c6c88f481cd-21x18.png"
        }
      ]
    },
    ...
  ]
}
```

## client.api.chat.endpoints

Returns a links object to all other chat endpoints.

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
    </tbody>
</table>

### Example Request

```javascript
client.api.chat.endpoints('kraken_test_user').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/chat/kraken_test_user",
    "emoticons":"https://api.twitch.tv/kraken/chat/kraken_test_user/emoticons",
    "badges": "https://api.twitch.tv/kraken/chat/kraken_test_user/badges"
  }
}
```