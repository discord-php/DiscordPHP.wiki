Discord is the main object of your Discord BOT Application

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Discord.html)
### `__construct([array $options = [] ])`
Construct the DiscordPHP BOT instance
```php
$discord = new Discord([
    'token' => 'bot-token',
]);
```
**Return**
* **Discord** the bot instance

### `close()`
Close the DiscordPHP Bot client
```php
$discord->close();
```

### `factory(string $class[, mixed $data = [] ][, bool $created = false ])`
Allows access to the part/repository factory.
The use of factory with part is possible with the `new Part($discord, $data, $created);`
```php
// Preferred way
$channel = new Channel($discord, ['name' = 'newchannel']);
// Is equivalent to:
$channel = $discord->factory(Channel::class, ['name' => 'newchannel']);
```
**Return**
* **Part** the bot Part Factory
* **Repository** the bot Repository Factory

### `getChannel(string $channel_id)`
Gets a channel by its snowflake ID.
```php
$channel = $discord->getChannel('012345678910111213');
```
**Return**
* **Channel** the [channel or private channel](Channel) part

### `getFactory()`
Gets the factory.
```php
$factory = $discord->getFactory();
```
**Return**
* **Factory** the bot Factory object

### `getHttpClient()`
Gets the HTTP client.
```php
$httpClient = $discord->getHttpClient();
```
**Return**
* **Http** the bot Http object

### `getLogger()`
Gets the logger being used.
```php
$logger = $discord->getLogger();
```
**Return**
* **LoggerInterface** the Logger interface

### `getLoop()`
Gets the loop being used by the bot client.
```php
$loop = $discord->getLoop();
```
**Return**
* **LoopInterface** the bot Loop interface

### `getVoiceClient(string $guild_id)`
Gets the bot voice client from a guild ID. Returns null if there is no voice client.
```php
$voiceClient = $discord->getVoiceClient('012345678910111213');
```
**Return**
* **VoiceClient** the bot Voice Client
* `null` the bot has no Voice Client

### `joinVoiceChannel(Channel $channel[, bool $mute = false ][, bool $deaf = true ][, LoggerInterface $logger = null ][, bool $check = true ])`
Joins a voice channel.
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

### `run()`
Starts the bot ReactPHP event loop.
```php
// Should be placed at bottom of the script
$discord->run();
```

### `updatePresence([Activity $activity = null ][, bool $idle = false ][, string $status = 'online' ][, bool $afk = false ])`
Updates the bot clients presence. See [Activity](Activity)

API Documentation: https://discord.com/developers/docs/topics/gateway#update-presence
```php
$activity = new Activity($discord, [
    'name' => 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    'type' => Activity::TYPE_WATCHING
]);

$discord->updatePresence($activity);
```

## Events
To handle various discord events, usually you can use `$discord->on(Event::EVENT_NAME, $callback);`

### ready
This event is called when the Discord BOT is ready (connected online).

Gateway events should be registered inside the ready event, which is emitted once when the bot first starts and has connected to the gateway.
```php
$discord->on('ready', function ($discord) {
    echo "Bot is ready.", PHP_EOL;
});
```