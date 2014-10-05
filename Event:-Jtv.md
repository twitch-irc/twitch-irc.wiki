_Used internally by the library_

Unless you really know what you are doing, you don't really need to catch this kind of event as it is used internally by the library.
```javascript
/**
 * @params {string} message
 */
```
**Javascript**
```javascript
client.addListener('jtv', function (message) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "jtv", (message) ->
  # Do your stuff.
```