User has left a channel.
```javascript
/**
 * @params {string} channel
 * @params {string} username
 */
```
**Javascript**
```javascript
client.addListener('part', function (channel, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "part", (channel, username) ->
  # Do your stuff.
```