User has joined a channel.
```javascript
/**
 * @params {string} channel
 * @params {string} username
 */
```
**Javascript**
```javascript
client.addListener('join', function (channel, username) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "join", (channel, username) ->
  # Do your stuff.
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)