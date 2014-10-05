_Used internally by the library_

Unless you really know what you are doing, you don't really need to catch this kind of event as it is used internally by the library.
```javascript
/**
 * @params {string} username
 * @params {string} value
 */
```
**Javascript**
```javascript
client.addListener('specialuser', function (username, value) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "specialuser", (username, value) ->
  # Do your stuff.
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)