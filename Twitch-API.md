# This feature is not available yet, but will be available on the next release of Twitch-IRC.

For a truly full-featured bot, you may want to add [Twitch API](https://github.com/justintv/Twitch-API) supports to it.

Feel free to change ``127.0.0.1`` to your external IP address when your bot goes live. I suggest to use ``127.0.0.1`` if your bot is not done yet and you're the only one testing it.

The port for the webserver can be changed in the configuration, but in the following example, we will be using ``6511``. Again, feel free to change it.

## Setup

- [Create a new application on Twitch](http://www.twitch.tv/kraken/oauth2/clients/new).
- ``Redirect URI``, is the callback: ``http://127.0.0.1:6511/auth/twitch/callback``
- Click Register.
- Copy the Client ID.
- Click on New Secret and copy the Client Secret.
- Go to your bot's configuration and add the oauth section to it. (see below)

```javascript
var irc = require('twitch-irc');

// Calling a new client..
var client = new irc.client({
    options: {
        database: './data',
        debug: true,
        debugIgnore: ['ping', 'chat', 'action'],
        logging: false,
        tc: 3
    },
    identity: {
        username: 'Username',
        password: 'oauth:your_oauth'
    },
    oauth: {
        port: 6511,
        clientID: 'your clientid',
        clientSecret: 'your clientsecret',
        scopes: 'user_read,channel_read'
    },
    channels: ['list', 'of', 'channels']
});

// Connect the client to server..
client.connect();

// Your events..
client.addListener('chat', function (channel, user, message) {
    // If the message starts with !hello..
    if (message.indexOf('!hello') === 0) {
        // Say something
        // https://github.com/Schmoopiie/twitch-irc/wiki/Command:-Say
        client.say(channel, 'Hey '+user.username+'! How you doing? Kappa');
    }
});
```

## Scopes

When requesting authorization from users, the scope parameter allows you to specify which permissions your app requires. These scopes are ties to the access token you receive upon a successful authorization. Without specifying scopes, your app only has access to basic information about the authenticated user. You may specify any or all of the following scopes:

- ``user_read``: Read access to non-public user information, such as email address.
- ``user_blocks_edit``: Ability to ignore or unignore on behalf of a user.
- ``user_blocks_read``: Read access to a user's list of ignored users.
- ``user_follows_edit``: Access to manage a user's followed channels.
- ``channel_read``: Read access to non-public channel information, including email address and stream key.
- ``channel_editor``: Write access to channel metadata (game, status, etc).
- ``channel_commercial``: Access to trigger commercials on channel.
- ``channel_stream``: Ability to reset a channel's stream key.
- ``channel_subscriptions``: Read access to all subscribers to your channel.
- ``user_subscriptions``: Read access to subscriptions of a user.
- ``channel_check_subscription``: Read access to check if a user is subscribed to your channel.
- ``chat_login``: Ability to log into chat and send messages.

## Register a channel

Now that your bot is fully configured, start it and either add a popup to your website or redirect the channel owners to ``http://127.0.0.1:6511`` (Again, if you use ``127.0.0.1``, the website cannot be accessed remotly)

When the channel owner visits this website, he will be redirected to Twitch.tv and will have to authorize your application. Once authorized, the bot will manage the tokens by itself. The tokens are stored inside the ``tokens`` collection. Use the [database manager](https://github.com/Schmoopiie/twitch-irc/wiki/Database) if you want to manage it.

![](http://i.imgur.com/lWvBCIm.jpg)