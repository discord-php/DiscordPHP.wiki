# Retrieving Guilds and Channels

First off, make sure you have followed the basic setup in the readme. If you haven't, here it is again:

```php
<?php

use Discord\Discord;

// Email/Password for Discord
$email_address = 'email@email.com';
$password = 'my_password';

// Try log into Discord!
$discord = new Discord($email_address, $password);
```

### Guilds (Servers)
```php
/**
 * Returns an array of DiscordGuild objects.
 */
$guilds = $discord->getGuilds('user_id'); // At the moment, we can't pull the user ID. This will be fixed in a future version.

/**
 * Returns a DiscordGuild object with the specified ID.
 */
$my_guild = $discord->findGuild('guild_id');

/**
 * Returns an array of DiscordChannel objects.
 */
$my_guilds_channels = $my_guild->getChannels();
```

### Channels
```php
/**
 * Returns a DiscordChannel object with the specified ID.
 */
$my_channel = $discord->findChannel('channel_id');

/**
 * Sends a message to the channel.
 */
$my_channel->sendMessage('Hello world!'); // At the moment, mentions do not work.
```

When finished, we recommend logging out:

```php
/**
 * Logs out of Discord.
 */
$discord->getClient()->logout();
```