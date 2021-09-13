Discord is the main object of your Discord BOT Application

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html)
### [__construct()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method___construct)
Creates a Discord client instance.
```php
function __construct([array<string|int, mixed> $options = [] ]) : mixed
```

**Example**
```php
$discord = new Discord([
    'token' => 'bot-token',
]);
```
**Return**
* **Discord** the bot instance

### [close()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_close)
Closes the Discord client.
```php
funcion close([bool $closeLoop = true ]) : void
```

**Example**
```php
$discord->close();
```

### [factory()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_factory)
Allows access to the part/repository factory.
```php
function factory(string $class[, mixed $data = [] ][, bool $created = false ]) : Part|AbstractRepository
```

The use of factory with part is possible with the `new Part($discord, $data, $created);`

**Example**
```php
// Preferred way
$channel = new Channel($discord, ['name' = 'newchannel']);
// Is equivalent to:
$channel = $discord->factory(Channel::class, ['name' => 'newchannel']);
```
**Return**
* **Part** the bot Part Factory
* **Repository** the bot Repository Factory

### [getChannel()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getChannel)
Gets a channel.
```php
function getChannel(string|int $channel_id) : Channel|null
```

**Example**
```php
$channel = $discord->getChannel('012345678910111213');
```
**Return**
* **Channel** the [channel or private channel](Channel) part

### [getFactory()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getFactory)
Gets the factory.
```php
function getFactory() : Factory
```

**Example**
```php
$factory = $discord->getFactory();
```
**Return**
* **Factory** the bot Factory object

### [getHttpClient()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getHttpClient)
Gets the HTTP client.
```php
function getHttpClient() : Http
```

**Example**
```php
$httpClient = $discord->getHttpClient();
```
**Return**
* **Http** the bot Http object

### [getLogger()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getLogger)
Gets the logger being used.
```php
function getLogger() : LoggerInterface
```

**Example**
```php
$logger = $discord->getLogger();
```
**Return**
* **LoggerInterface** the Logger interface

### [getLoop()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getLoop)
Gets the loop being used by the bot client.
```php
function getLoop() : LoopInterface
```

**Example**
```php
$loop = $discord->getLoop();
```
**Return**
* **LoopInterface** the bot Loop interface

### [getVoiceClient()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_getVoiceClient)
Gets the bot voice client from a guild ID. Returns null if there is no voice client.
```php
function getVoiceClient(string $guild_id) : VoiceClient|null
```

**Example**
```php
$voiceClient = $discord->getVoiceClient('012345678910111213');
```
**Return**
* **VoiceClient** the bot Voice Client
* `null` the bot has no Voice Client

### [joinVoiceChannel()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_joinVoiceChannel)
Joins a voice channel.
```php
function joinVoiceChannel(Channel $channel[, bool $mute = false ][, bool $deaf = true ][, LoggerInterface|null $logger = null ][, bool $check = true ]) : PromiseInterface
```

**Example**
```php
$discord->joinVoiceChannel($channel)->then(function (VoiceClient $vc) {
    echo "Joined voice channel.\r\n";
    $vc->playFile('myfile.mp3');
}, function ($e) {
    echo "There was an error joining the voice channel: {$e->getMessage()}\r\n"; 
});
```
**Return**
* **PromiseInterface** the promise when bot has joined the voice channel

### [run()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_run)
Starts the ReactPHP event loop.
```php
function run() : void
```

**Example**
```php
// Should be placed at bottom of the script
$discord->run();
```

### [updatePresence()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html#method_updatePresence)
Updates the clients presence.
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
To handle various events from Discord, you can use `$discord->on(EVENTNAME, CALLBACK);`

### [ready](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-WebSockets-Event.html#constant_READY)
This event is called when the Discord BOT is ready (connected online).
```php
const READY = 'READY' 
```

Gateway events should be registered inside the ready event, which is emitted once when the bot first starts and has connected to the gateway.

**Example**
```php
$discord->on('ready', function ($discord) {
    echo "Bot is ready.", PHP_EOL;
});
```