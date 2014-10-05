Connecting to a server.
```javascript
/**
 * @params {string} address
 * @params {integer} port
 */
```
**Javascript**
```javascript
client.addListener('connecting', function (address, port) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "connecting", (address, port) ->
  # Do your stuff.
```