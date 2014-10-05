Used for private groups.

There is no documentation by Twitch of what it does and when it is triggered.
```javascript
/**
 * @params {string} room
 */
```
**Javascript**
```javascript
client.addListener('roomdeleted', function (room) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "roomdeleted", (room) ->
  # Do your stuff.
```