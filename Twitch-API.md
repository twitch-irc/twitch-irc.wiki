For a full-featured bot, you may want to add [Twitch API](https://github.com/justintv/Twitch-API) supports to it.

Change ``127.0.0.1`` to your external IP address when your bot is no longer in production. If you have any issues while using your external IP address, try with ``0.0.0.0``, otherwise it has to be a firewall issue.

The port for the web server can be changed in the configuration, but in the following example, we will be using ``6511``.

## Setup

- [Create a new application on Twitch](http://www.twitch.tv/kraken/oauth2/clients/new).
- Redirect URI should be: ``http://127.0.0.1:6511/auth/twitch/callback``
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

You may now send the channel owners to your website on port ``6511``.

The library will do everything for you. It will store the new tokens for channels in the database and fetch it when you request something from the API.

![](http://i.imgur.com/lWvBCIm.jpg)

## Using the Twitch API

You may want to check the [Twitch API documentation on GitHub](https://github.com/justintv/Twitch-API/tree/master/v3_resources) to use this feature.

**Parameters**

- ``channel``: {String} Channel name for the request. (Can be null)
- ``method``: {String} Can be GET, PUT, POST or DELETE.
- ``path``: {String} Path of the endpoint.
- ``params``: {Object} Parameters for the request.

Specifying the ``channel`` allows the library to query the database for the oauth token of the channel to place the request. ``channel`` MUST have the required scope for the request.

```javascript
client.addListener('chat', function (channel, user, message) {
    if (message.toLowerCase() === '!getblocks') {
        client.api.twitch(
            channel,
            'GET',
            '/users/schmoopiie/blocks',
            {
                limit: 5
            },
            function (error, statusCode, response) {
                if (error) {
                    console.log(error);
                    return;
                }
                console.log('Status code: ' + statusCode);
                console.log('Response from Twitch API:');
                console.log(JSON.stringify(response));
            }
        );
    }
});
```