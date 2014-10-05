Channel enabled or disabled slow mode.
```javascript
/**
 * @params {string} channel
 * @params {boolean} enabled
 * @params {string} length
 */
```
**Javascript**
```javascript
client.addListener('slowmode', function (channel, enabled, length) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "slowmode", (channel, enabled, length) ->
  # Do your stuff.
```