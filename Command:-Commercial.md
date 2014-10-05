Run commercial on a channel for X seconds.

Available lengths (seconds) are 30, 60, 90, 120, 150, 180. Not using one of these values will result as a commercial of 30 seconds.
```javascript
/**
 * @params {string} channel
 * @params {integer} seconds
 */
```
**Javascript**
```javascript
client.commercial('channel', 30);
```

**Coffeescript**
```coffeescript
client.commercial "channel", 30
```