_Used internally by the library_

Unless you really know what you are doing, you don't really need to catch this kind of event as it is used internally by the library.
```javascript
/**
 * @params {string} username
 * @params {string} message
 */
```
**Javascript**
```javascript
client.addListener('twitchnotify', function (username, message) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "twitchnotify", (username, message) ->
  # Do your stuff.
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)