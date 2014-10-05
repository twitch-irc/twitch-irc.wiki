Received the list of mods of a channel.
```javascript
/**
 * @params {string} channel
 * @params {array} mods
 */
```
**Javascript**
```javascript
client.addListener('mods', function (channel, mods) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "mods", (channel, mods) ->
  # Do your stuff.
```