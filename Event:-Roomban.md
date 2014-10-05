Used for private groups.

There is no documentation by Twitch of what it does and when it is triggered.
```javascript
/**
 * @params {string} room
 * @params {string} username
 */
```
**Javascript**
```javascript
client.addListener('roomban', function (room, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "roomban", (room, username) ->
  # Do your stuff.
```