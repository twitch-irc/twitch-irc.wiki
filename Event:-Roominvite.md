Used for private groups.

There is no documentation by Twitch of what it does and when it is triggered.
```javascript
/**
 * @params {string} room
 * @params {string} by username
 */
```
**Javascript**
```javascript
client.addListener('roominvite', function (room, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "roominvite", (room, username) ->
  # Do your stuff.
```