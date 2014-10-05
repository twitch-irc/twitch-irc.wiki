Channel is now hosting another broadcaster.
```javascript
/**
 * @params {string} channel
 * @params {string} target
 * @params {string} remains
 */
```
**Javascript**
```javascript
client.addListener('hosting', function (channel, target, remains) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "hosting", (channel, target, remains) ->
  # Do your stuff.
```