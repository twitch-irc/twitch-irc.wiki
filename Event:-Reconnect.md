Client is trying to reconnect to server.

**Javascript**
```javascript
client.addListener('reconnect', function () {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "reconnect", ->
  # Do your stuff.
```