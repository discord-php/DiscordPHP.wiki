Discord is the main object of your Discord BOT Application

```php
use Discord\Discord;
```

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#methods)
### [__construct()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method___construct)
Creates a Discord Bot client instance.
```php
function __construct([array<string|int, mixed> $options = [] ]) : mixed
```
**Return**
* **Discord** the Bot client object

**Example**
```php
$discord = new Discord([
    'token' => 'bot-token',
]);
```

### [close()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_close)
Closes the Discord Bot client.
```php
function close([bool $closeLoop = true ]) : void
```

**Example**
```php
// Regular close
$discord->close();
```
```php
// Graceful close (invalidate session & turn Bot offline)
$discord->close(false);
$loop = $discord->getLoop();
$loop->futureTick([$loop, 'stop']);
```
Note: If you are on development and doing regular restarts, it is preferably to use the first example, as the second example will need you to re-authenticate the session to Discord and may get you rate limit quicker if you frequently do that.

### [factory()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_factory)
Creates a Part or Repository inside the Bot client.
```php
function factory(string $class[, mixed $data = [] ][, bool $created = false ]) : Part|AbstractRepository
```

The use of factory with part is possible with the `new Part($discord, $data, $created);`

**Return**
* **Part** or **AbstractRepository**

**Example**
```php
// Preferred way
$channel = new Channel($discord, ['name' => 'newchannel']);
// Is equivalent to:
$channel = $discord->factory(Channel::class, ['name' => 'newchannel']);
```

### [getChannel()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getChannel)
Gets a channel from the Bot cache by Snowflake ID.
```php
function getChannel(string|int $channel_id) : Channel|null
```
**Return**
* **Channel** the [Channel, Thread, or Private Channel](Channel) Part

**Example**
```php
$channel = $discord->getChannel('192180797392814081');
```

### [getFactory()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getFactory)
Gets the factory being used by the Bot client.
```php
function getFactory() : Factory
```
**Return**
* **Factory** the Factory object

**Example**
```php
$factory = $discord->getFactory();
```

### [getHttpClient()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getHttpClient)
Gets the [Discord HTTP client](https://github.com/discord-php/DiscordPHP-Http) being used by the Bot client.
```php
function getHttpClient() : Http
```
**Return**
* **Http** the DiscordPHP Http object

**Example**
```php
$httpClient = $discord->getHttpClient();
```

### [getLogger()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getLogger)
Gets the PSR-3 logger being used by the Bot client.
```php
function getLogger() : LoggerInterface
```
**Return**
* **LoggerInterface** the Logger interface

**Example**
```php
$logger = $discord->getLogger();
```

### [getLoop()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getLoop)
Gets the [ReactPHP event loop](https://github.com/reactphp/event-loop) loop being used by the Bot client.
```php
function getLoop() : LoopInterface
```
**Return**
* **LoopInterface** Loop interface

**Example**
```php
$loop = $discord->getLoop();
```

### [getVoiceClient()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getVoiceClient)
Gets the bot voice client from a guild ID. Returns null if there is no voice client.
```php
function getVoiceClient(string $guild_id) : VoiceClient|null
```
**Return**
* **VoiceClient** the bot Voice Client
* `null` the bot has no Voice Client

**Example**
```php
$voiceClient = $discord->getVoiceClient('115233111977099271');
```

### [joinVoiceChannel()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_joinVoiceChannel)
Joins a voice channel.
```php
function joinVoiceChannel(Channel $channel[, bool $mute = false ][, bool $deaf = true ][, LoggerInterface|null $logger = null ][, bool $check = true ]) : PromiseInterface
```
**Return**
* **PromiseInterface** the promise when Bot has joined the voice channel

**Example**
```php
$channel = $discord->getChannel('192180797392814081'); // Get the voice channel by ID

$discord->joinVoiceChannel($channel)->done(function (VoiceClient $vc) {
    echo "Joined voice channel.\r\n";
    $vc->playFile('myaudio.mp3');
}, function ($e) {
    echo "There was an error joining the voice channel: {$e->getMessage()}\r\n"; 
});
```

### [run()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_run)
Run the Bot client, starts the ReactPHP event loop.
```php
function run() : void
```

**Example**
```php
// Should be placed at bottom of the script
$discord->run();
```

### [updatePresence()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_updatePresence)
Updates the Bot client's presence and status.
```php
function updatePresence([Activity|null $activity = null ][, bool $idle = false ][, string $status = 'online' ][, bool $afk = false ]) : void
```
See [Activity](Activity)

API Documentation: https://discord.com/developers/docs/topics/gateway#update-presence

**Example**
```php
$activity = new Activity($discord, [
    'name' => 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    'type' => Activity::TYPE_WATCHING
]);

$discord->updatePresence($activity);
```

## Events
To handle various events from Discord, you can use `$discord->on(string EVENTNAME, callable CALLBACK);`

### ready
Unlike "READY", this event is emitted once when the Discord BOT is ready (e.g. after start-up tasks like loadAllMembers is done).

Gateway event listeners should be registered inside this event.

**Example**
```php
$discord->on('ready', function ($discord) {
    echo "Bot is ready.", PHP_EOL;
});
```

### reconnected
This event is called when the Bot client's web socket has successfully reconnected to Discord server.

**Example**
```php
$discord->on('reconnected', function ($discord) {
    echo "Bot is reconnected.", PHP_EOL;
});
```

### closed
This event is called when `$discord->close()` is called.

**Example**
```php
$discord->on('closed', function ($discord) {
    // do something, e.g. clean up
});
```

### raw
**This is only for advanced users.**

This event is called when any enabled events from gateway is dispatched from the Bot client's web socket containing the raw data, before the respective `Repository` and `Part` is formed.

**Example**
```php
$discord->on('raw', function ($data, $discord) {
    // $data contains the payload after json_decode()
});
```

### heartbeat
**This is only for advanced users.**

This event is called frequently when the heartbeat packet is being sent. You should not run a heavy code here as it might prevent the heartbeat being sent and would interrupt connection to Discord.

**Example**
```php
$discord->on('heartbeat', function ($sequence, $discord) {

});
```

### heartbeat-ack
**This is only for advanced users.**

This event is called frequently when the heartbeat packet is acknowledged. Around 60 seconds periodically, useful if you want to run regular tasks.

**Example**
```php
$discord->on('heartbeat-ack', function ($time, $discord) {
    // $time contains the duration between previous heartbeat
});
```

### error
**This is only for advanced users.**

This event is called the Bot client's web socket error occurred.
The web socket connection is immediately closed so you cannot interrupt this event.

**Example**
```php
$discord->on('error', function ($error, $discord) {
    // do something e.g. log the error or do clean up
});
```

### raw
**This is only for advanced users.**

This event is called when any enabled events from gateway is dispatched from the Bot client's web socket containing the raw data, before the respective `Repository` and `Part` is formed.

**Example**
```php
$discord->on('raw', function ($data, $discord) {
    // $data contains the payload after json_decode()
});
```