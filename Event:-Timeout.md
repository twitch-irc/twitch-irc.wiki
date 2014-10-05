Someone has been timed out on a channel.
```javascript
/**
 * @params {string} channel
 * @params {string} username
 */
```
**Javascript**
```javascript
client.addListener('timeout', function (channel, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "timeout", (channel, username) ->
  # Do your stuff.
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)