## Available utils..

- [Cronjobs](./Utils#cronjobs)
- [Levenshtein](./Utils#levenshtein)
- [Raffle](./Utils#raffle)
- [Symbols](./Utils#symbols)
- [Uppercase](./Utils#uppercase)

## Cronjobs

Create new cron jobs, start and stop them at will.

```javascript
// Create a new cron job..
var cronJob = client.utils.cronjobs('* * * * * *', function() {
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

**Predefined scheduling definitions**
* Seconds: 0-59
* Minutes: 0-59
* Hours: 0-23
* Day of Month: 1-31
* Months: 0-11
* Day of Week: 0-6

## Levenshtein

The levenshtein distance is a string metric for measuring the difference between two sequences.

**Parameters**

- ``string``: {String} String to compare.
- ``string``: {String} Second string to compare.
- ``caseSensitive``: {Boolean} Enable case sensitive. (Default is false)

```javascript
// Simple comparison..
client.utils.levenshtein('test string for levenshtein', 'test string for levenshtein');
=> 0

// Comparison is not case sensitive by default..
client.utils.levenshtein('test string for levenshtein', 'test STRING for levenshtein');
=> 0

// Make the comparison case sensitive..
client.utils.levenshtein('test string for levenshtein', 'test STRING for levenshtein', true);
=> 6

// Completely different strings..
client.utils.levenshtein('test string for levenshtein', 'why hello there!');
=> 22

client.utils.levenshtein('test string for levenshtein', 'test string');
=> 16
```

## Raffle

Simple raffle manager.

```javascript
// Add user schmoopiie to channel_name's raffle.
client.utils.raffle.enter('channel_name', 'schmoopiie');

// Remove user schmoopiie from channel_name's raffle.
client.utils.raffle.leave('channel_name', 'schmoopiie');

// Picks a random user who entered the raffle for channel_name.
console.log(client.utils.raffle.pick('channel_name'));

// Reset the raffle for channel_name.
client.utils.raffle.reset('channel_name');

// Returns how many people entered the raffle.
console.log(client.utils.raffle.count('channel_name'));

// Check if user schmoopiie is participating in channel_name's raffle.
if (client.utils.raffle.isParticipating('channel_name', 'schmoopiie')) {
    console.log('Yep, the user is participating!');
} else {
    console.log('Nope, the user is not participating!');
}
```

## Symbols

Percentage of a string that is symbol.

**Parameters**

- ``string``: {String} String to analyze.

```javascript
client.utils.symbols('hello');
=> 0

client.utils.symbols('ƒ hello ƒ');
=> 0.23

// Common characters, such as @!.,;=+ etc.. are ignored.
client.utils.symbols('ßü@!~sb¦?-ð');
=> 0.37
```
## Uppercase

Percentage of a string that is uppercase.

**Parameters**

- ``string``: {String} String to analyze.

```javascript
client.utils.uppercase('hello');
=> 0

client.utils.uppercase('HELLO');
=> 1

client.utils.uppercase('heLLo');
=> 0.4

client.utils.uppercase('Schmoopiie@gmail.com');
=> 0.05
```