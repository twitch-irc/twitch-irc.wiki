# This feature is not available yet, but will be available on the next release of Twitch-IRC.

These are RTMP ingest points. By directing an RTMP stream with your `stream_key` injected into the `url_template`, you will broadcast your content live on Twitch.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.ingests.get](./Twitch-API:-Ingests#clientapiingestsget) | Get list of ingests |

## client.api.ingests.get

Returns a list of ingest objects.

### Example Request

```javascript
client.api.ingests.get().then(function (result) {
    console.log(result);
}, function (err) {
    console.log('Error code '+err);
});
```

### Example Response

```json
{
  "_links": {
    "self": "https://api.twitch.tv/kraken/ingests"
  },
  "ingests": [
    {
      "name": "EU: Amsterdam, NL" ,
      "default": false ,
      "_id": 24 ,
      "url_template": "rtmp://live-ams.twitch.tv/app/{stream_key}",
      "availability":1.0
    },
    ...
  ]
}
```

### Errors
`503` if error retrieving ingest status.