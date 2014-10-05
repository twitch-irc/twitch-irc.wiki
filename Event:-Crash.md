Client crashed.
```javascript
/**
 * @params {string} message
 * @params {string} stack
 */
```
**Javascript**
```javascript
client.addListener('crash', function (message, stack) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "crash", (message, stack) ->
  # Do your stuff.
```