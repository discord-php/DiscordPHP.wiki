Formerly known as slash commands, DiscordPHP v7+ supports all types of [Discord Application Commands](https://discord.com/developers/docs/interactions/application-commands)

Here is the example of `/ping` command:
```php
<?php

include __DIR__.'/vendor/autoload.php';

use Discord\Builders\MessageBuilder;
use Discord\Discord;
use Discord\Parts\Interactions\Command\Command; // Please note to use this correct namespace!
use Discord\Parts\Interactions\Interaction;

$discord = new Discord(['token'=> 'your bot token']); // DiscordCommandClient works too
```
```php
$discord->on('ready', function (Discord $discord) {
    // When bot is ready, attempt to create a global slash command "/ping"
    // After the command created successfully in your bot, please remove this code
    $command = new Command($discord, ['name' => 'ping', 'description' => 'pong']);
    $discord->application->commands->save($command);
});
```

Alternatively, you can register a command using the `Discord\Builders\CommandBuilder` class:
```php
use Discord\Builders\CommandBuilder;

$discord->on('ready', function (Discord $discord) {
    // When bot is ready, attempt to create a global slash command "/ping"
    // After the command created successfully in your bot, please remove this code
    $discord->application->commands->save(
        $discord->application->commands->create(CommandBuilder::new()
            ->setName('ping')
            ->setDescription('pong')
            ->toArray()
        )
    );
});
```

Then:
```php
// Handle the command
$discord->listenCommand('ping', function (Interaction $interaction) {
    // Respond the /ping command with interaction message "pong!"
    $interaction->respondWithMessage(MessageBuilder::new()->setContent('Pong!'));
});
```
Command is registered:

![discordslashcommandping](https://user-images.githubusercontent.com/87897282/175756310-9cf49100-a243-4f65-b692-7b640c9877bd.png)

Handle reply:

![discordslashcommandpingresponse](https://user-images.githubusercontent.com/87897282/175756626-2b26dec6-84fe-43c6-8fe5-68a5667983cb.png)


For more information about `Interaction`, see [the documentation](https://discord-php.github.io/DiscordPHP/#interactions).

> **Note**: Command is part of data tied to your Bot Application and Guild, NOT your code. Therefore registering command should be only done once or when the command definition needs to be updated. NOT everytime your bot starts & ready.

## Application Command scope

You may notice that your command does not show up in the guild even if it's already registered or showing in the Bot's Direct Message.

In order for your global application command to show up in a guild, you must authorize the Bot using `applications.commands` scope, the URL can be generated from [Discord Developers Portal](https://discord.com/developers/applications)
![discordapplicationcommandsscope](https://user-images.githubusercontent.com/87897282/175756207-43c05426-9adf-4e1a-a71b-cd64b1f87c0b.png)

And then you can double check the command in **Server Settings** > **Integrations**

![discordapplicationcommandintegration](https://user-images.githubusercontent.com/87897282/175756392-47050fa2-8403-42e3-8f52-2c3d068db7d3.png)

## Guild Command

Just like global application commands, but you need to save it in the [Guild](Guild) commands repository instead.

```php
$guildCommand = new Command($discord, ['name' => 'ping', 'description' => 'Pong!']);
$guild->commands->save($guildCommand);
```

## Deleting command

To delete a registered command, get the command id by right clicking the command prompt (make sure your developer setting is enabled):

* Chat input command: Type the command first (e.g. /dphp), select the command from your bot, and right click on the command at top of the input

![gambar](https://github.com/discord-php/DiscordPHP/assets/87897282/524f8368-9fa4-4b53-97ef-b234a32c4abe)

* All command type: Go to Server Settings > Apps: Integrations > Select the bot > below commands, right click on the command you want to remove

![gambar](https://github.com/discord-php/DiscordPHP/assets/87897282/40ff9354-8990-40ab-97a2-17d9b3c1b7fb)

Run the code once (replace 123123123123123123 with the copied Command ID):

- For Global Command:
```php
$discord->on('ready', function (Discord $discord) {
    // When bot is ready, attempt to remove a global slash command "/blep"
    // After the command deleted successfully in your bot, please remove this code
    $discord->application->commands->delete('123123123123123123')->done();
});
```

- For Guild Command:
```php
$guild->application->commands->delete('123123123123123123')->done();
```


## Old Slash Library

> If you are previously using DiscordPHP v6.x linked with [DiscordPHP-Slash](https://github.com/discord-php/DiscordPHP-Slash), slash commands are now integrated into the main library. **You no longer need the DiscordPHP-Slash library anymore**!
>
> Read how to upgrade here: https://github.com/discord-php/DiscordPHP/blob/master/V7_CONVERSION.md#slash-commands