Connected to server.
```javascript
/**
 * @params {string} address
 * @params {integer} port
 */
```
**Javascript**
```javascript
client.addListener('connected', function (address, port) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "connected", (address, port) ->
  # Do your stuff.
```