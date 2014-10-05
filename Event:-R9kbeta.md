Channel enabled or disabled R9K mode.
```javascript
/**
 * @params {string} channel
 * @params {boolean} enabled
 */
```
**Javascript**
```javascript
client.addListener('r9kbeta', function (channel, enabled) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "r9kbeta", (channel, enabled) ->
  # Do your stuff.
```