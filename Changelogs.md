##v1.1.0
* Bunch of [new utils](https://github.com/Schmoopiie/twitch-irc/wiki/Utils) for a faster bot development.
* Change the database directory name by setting ``database`` in your options, as shown on the [Twitch API example](https://github.com/Schmoopiie/twitch-irc/wiki/Twitch-API).
* Client can be called with no options at all.
* Database folder will not be created unless you are using this feature.
* If no server is set in the options, the client will try to find a server available before connecting, which will prevent unwanted disconnections.
* Gracefully reconnect to Twitch if they send a request to reconnect.
* Ignoring the ``identity`` field in the options will connect the client as anonymous.
* New command to [disconnect](https://github.com/Schmoopiie/twitch-irc/wiki/Command:-Disconnect) from server.
* New command to [send a RAW message to the server](https://github.com/Schmoopiie/twitch-irc/wiki/Command:-Raw).
* New logger level called ``info``, it can be disabled with debugIgnore.
* Rejoin all channels if the client gets disconnected.
* Returning mod and broadcaster in the special array of the user object. ([See documentation](https://github.com/Schmoopiie/twitch-irc/wiki/User-object))
* Start and stop a [cron job](https://github.com/Schmoopiie/twitch-irc/wiki/Utils#cronjobs) whenever you want.
* Supports any [Twitch API](https://github.com/justintv/twitch-api) calls and OAuth 2.0. ([See documentation](https://github.com/Schmoopiie/twitch-irc/wiki/Twitch-API))

##v1.0.4
* Check for updates. ([See configuration](https://github.com/Schmoopiie/twitch-irc/wiki#configuration))
* Database now supports [Promises](https://www.promisejs.org/). ([See documentation](https://github.com/Schmoopiie/twitch-irc/wiki/Database))