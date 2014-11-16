# This feature is not available yet, but will be available on the next release of Twitch-IRC.

Chat is where Twitch users can interact with each other while watching a stream.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.chat.endpoints](./Twitch-API:-Chat#clientapichatendpoints) | Get links object to other chat endpoints |
| [client.api.chat.emoticons](./Twitch-API:-Chat#clientapichatemoticons) | Get list of every emoticon object |

## client.api.chat.endpoints

Returns a links object to all other chat endpoints.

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