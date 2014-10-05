Chat of a channel got cleared.
```javascript
/**
 * @params {string} channel
 */
```
**Javascript**
```javascript
client.addListener('clearchat', function (channel) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "clearchat", (channel) ->
  # Do your stuff.
```