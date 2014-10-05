Received message on a channel.
```javascript
/**
 * @params {string} channel
 * @params {object} user
 * @params {string} message
 */
```
**Javascript**
```javascript
client.addListener('chat', function (channel, user, message) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
module.exports = (client) ->
client.addListener "chat", (channel, user, message) ->
  # Do your stuff.
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)