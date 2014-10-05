Got disconnected from server.
```javascript
/**
 * @params {string} reason
 */
```
**Javascript**
```javascript
client.addListener('disconnected', function (reason) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "disconnected", (reason) ->
  # Do your stuff.
```