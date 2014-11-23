# Work in Progress

These are members of the Twitch community who have a Twitch account. If broadcasting, they can own a stream that they can broadcast on their channel. If mainly viewing, they might follow or subscribe to channels.

| Endpoint | Description |
| ---- | --------------- |
| [client.api.users.get](./Twitch-API:-Users#clientapiusersget) | Get user object |
| [client.api.users.user](./Twitch-API:-Users#clientapiusersuser) | Get user object |
| [client.api.users.followed](./Twitch-API:-Users#clientapiusersfollowed) | Get list of streams user is following |
| [client.api.users.videos](./Twitch-API:-Users#clientapiusersvideos) | Get list of videos belonging to channels user is following |

## client.api.users.get

Returns a user object.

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
client.api.users.get('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "type": "user",
  "name": "test_user1",
  "created_at": "2011-03-19T15:42:22Z",
  "updated_at": "2012-06-14T00:14:27Z",
  "_links": {
    "self": "https://api.twitch.tv/kraken/users/test_user1"
  },
  "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-profile_image-6947308654ad603f-300x300.jpeg",
  "_id": 21229404,
  "display_name": "test_user1",
  "bio": "test bio woo I'm a test user"
}
```

## client.api.users.user

Returns a user object.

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
    </tbody>
</table>

### Example Request

```javascript
client.api.users.user('test_user1').then(function (result) {
    console.log(result);
}, function (err) {
    console.log(err);
});
```

### Example Response

```json
{
  "type": "user",
  "name": "test_user1",
  "created_at": "2011-06-03T17:49:19Z",
  "updated_at": "2012-06-18T17:19:57Z",
  "_links": {
    "self": "https://api.twitch.tv/kraken/users/test_user1"
  },
  "logo": "http://static-cdn.jtvnw.net/jtv_user_pictures/test_user1-profile_image-62e8318af864d6d7-300x300.jpeg",
  "_id": 22761313,
  "display_name": "test_user1",
  "email": "asdf@asdf.com",
  "partnered": true,
  "bio": "test bio woo I'm a test user"
}
```

## client.api.users.followed

Returns a list of stream objects that the authenticated user is following.

*__Authenticated__*, required scope: `user_read`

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
            <td><code>hls</code></td>
            <td>optional</td>
            <td>bool</td>
            <td>If set to true, only returns game objects with streams using HLS.</td>
        </tr>
    </tbody>
</table>

### Example Request

```javascript
client.api.users.followed('channel', 25, 0, false).then(function (result) {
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

## client.api.users.videos

Returns a list of video objects from channels that the authenticated user is following.

*__Authenticated__*, required scope: `user_read`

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
    </tbody>
</table>

### Example Request

```javascript
client.api.users.videos('channel', 25, 0).then(function (result) {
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