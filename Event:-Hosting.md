Channel is now hosting another broadcaster.

**Note**: ``Remains`` can only be seen by the person who changes the hosting.

```javascript
/**
 * @params {string} channel
 * @params {string} target
 * @params {string} remains
 */
```
**Javascript**
```javascript
client.addListener('hosting', function (channel, target, remains) {
    // Do your stuff.
});
```
**Coffeescript**
```coffeescript
client.addListener "hosting", (channel, target, remains) ->
  # Do your stuff.
```