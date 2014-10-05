Channel enabled or disabled subscribers-only mode.
```javascript
/**
 * @params {string} channel
 * @params {boolean} enabled
 */
```
**Javascript**
```javascript
client.addListener('subscriber', function (channel, enabled) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "subscriber", (channel, enabled) ->
  # Do your stuff.
```