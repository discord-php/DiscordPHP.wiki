Formerly known as slash commands, DiscordPHP v7+ supports all types of [Discord Application Commands](https://discord.com/developers/docs/interactions/application-commands)

Here is the example of `/ping` command:
```php
use Discord\Parts\Interactions\Command\Command; // Notice to use this correct namespace!

$discord->on('ready', function (Discord $discord) {
    // When bot is ready, attempt to create a global slash command
    $command = new Command($discord, ['name' => 'ping', 'description' => 'Pong!']);
    $discord->application->commands->save($command);
});

// Handle the command
$discord->listenCommand('ping', function (Interaction $interaction) {
    // Respond the /ping command with interaction message "pong!"
    $interaction->respondWithMessage(MessageBuilder::new()->setContent('pong!'));
});
```
![discordslashcommandping](https://user-images.githubusercontent.com/87897282/175756310-9cf49100-a243-4f65-b692-7b640c9877bd.png)


For more information about `Interaction`, see [the documentation](https://discord-php.github.io/DiscordPHP/#interactions).

Note: In order for your global application command to show up in a guild, you must authorize the Bot using `applications.commands` scope, the URL can be generated from Discord Developers Portal
![discordapplicationcommandsscope](https://user-images.githubusercontent.com/87897282/175756207-43c05426-9adf-4e1a-a71b-cd64b1f87c0b.png)

And then you can double check the command in **Server Settings** > **Integrations**

![discordapplicationcommandintegration](https://user-images.githubusercontent.com/87897282/175756392-47050fa2-8403-42e3-8f52-2c3d068db7d3.png)

