Received action message on a channel. (/me &lt;message&gt;)
```javascript
/**
 * @params {string} channel
 * @params {object} user
 * @params {string} message
 */
```
**Javascript**
```javascript
module.exports = function(client) {
    client.addListener('action', function (channel, user, message) {
        // Do your stuff.
    });
};
```
**Coffeescript**
```coffeescript
module.exports = (client) ->
  client.addListener "action", (channel, user, message) ->
    # Do your stuff.
  return
```

**You may also want to read this**
- [Informations returned by the user object](https://github.com/Schmoopiie/twitch-irc/wiki/User-object)