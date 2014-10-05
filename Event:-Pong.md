Sent a PING request ? PONG.
```javascript
/**
 * @params {float} latency
 */
```
**Javascript**
```javascript
client.addListener('pong', function (latency) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "pong", (latency) ->
  # Do your stuff.
```