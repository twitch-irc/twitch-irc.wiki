# This feature is not available yet.

Create new cron jobs, start and stop them at will.

**Examples**

```javascript
// Create a new cron job..
var cronJob = client.cron('* * * * * *', function() {
    console.log('You will see this message every second for 10 seconds.');
});

// Start it in 3 seconds..
setTimeout(function(){
    cronJob.start();
}, 3000);

// Stop it in 13 seconds..
setTimeout(function(){
    cronJob.stop();
}, 13000);
```