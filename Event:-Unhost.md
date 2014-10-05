Channel ended the current hosting.
```javascript
/**
 * @params {string} channel
 * @params {string} remains
 */
```
**Javascript**
```javascript
client.addListener('unhost', function (channel, remains) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "unhost", (channel, remains) ->
  # Do your stuff.
```