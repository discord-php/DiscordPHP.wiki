Options are part of [Components](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Component.html).
```php
use Discord\Parts\Interactions\Command\Option;
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#methods)
### [addChoice()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_addChoice)
### [addOption()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_addOption)
### [removeChoice()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_removeChoice)
### [removeOption()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_removeOption)
### [setAutoComplete()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setAutoComplete)
### [setChannelTypes()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setChannelTypes)
### [setDescription()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setDescription)
### [setDescriptionLocalization()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setDescriptionLocalization)
### [setMaxLength()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setMaxLength)
### [setMaxValue()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setMaxValue)
### [setMinLength()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setMinLength)
### [setMinValue()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setMinValue)
### [setName()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setName)
### [setNameLocalization()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setNameLocalization)
### [setRequired()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setRequired)
### [setType()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#method_setType)

## [Types](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Interactions-Command-Option.html#constants)
### ATTACHMENT 
### BOOLEAN
### CHANNEL
### INTEGER
### MENTIONABLE
### NUMBER
### ROLE
### STRING
### SUB_COMMAND
### SUB_COMMAND_GROUP
### USER

***

## Add options to [Slash Commands](https://github.com/discord-php/DiscordPHP/wiki/Slash-Command)
In this case, the example proposed in the link above is used.

```php
use Discord\Builders\CommandBuilder;

//...

$discord->application->commands->save($discord->application->commands->create(CommandBuilder::new()
  ->setName('greet') 
  ->setDescriptions('Greet an user')
  ->addOption((new Option($discord))
    ->setName('user')
    ->setDescription('User to greet')
    ->setType(Option::USER)
    ->setRequired(true)
  )
  ->toArray()
));
```
> **:warning: Warning!**<br>
> Defining commands with the CommandBuilder no longer appears to be supported in `PHP 8.2` as `Creation of dynamic property is deprecated`

Then:
```php
// Handle
$discord->listenCommand('greet', function (Interaction $interaction) {
  $args = $interaction->data->options->toArray();
  $interaction->respondWithMessage(MessageBuilder::new()->setContent('Hello, <@[' . $args['user']['value'] . '>!'));
});
```
If you want an Object:
```php
// ...
  $args = (object)$interaction->data->options->toArray();
// ..
```
> **ⓘ Note**<br>
> If you need to easily recover the data instead of using the Collector you can do it like this BUT is not recommended, rather it is better to use the above method:
> ```php
>   $args = json_decode(json_encode($interaction->data->options));
> ```