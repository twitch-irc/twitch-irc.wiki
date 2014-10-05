User has joined a channel.
```javascript
/**
 * @params {string} channel
 * @params {string} username
 */
```
**Javascript**
```javascript
client.addListener('join', function (channel, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "join", (channel, username) ->
  # Do your stuff.
```