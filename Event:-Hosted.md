Channel is now hosted by another broadcaster.
```javascript
/**
 * @params {string} channel
 * @params {string} username
 * @params {string} viewers count
 */
```
**Javascript**
```javascript
client.addListener('hosted', function (channel, username, viewers) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "hosted", (channel, username, viewers) ->
  # Do your stuff.
```