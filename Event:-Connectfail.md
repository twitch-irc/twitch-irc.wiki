Reached maximum attempt to reconnect to server. (default is infinite)

**Javascript**
```javascript
client.addListener('connectfail', function () {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "connectfail", ->
  # Do your stuff.
```