Buttons are a part of [Component](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Component.html).
```php
use Discord\Builders\Components\Button;
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html)

### [new()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_new)
### [getCustomId()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_getCustomId)
### [getEmoji()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_getEmoji)
### [getLabel()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_getLabel)
### [getStyle()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_getStyle)
### [getURL()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_getURL)
### [isDisabled()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_isDisabled)
### [setListener()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setListener)
### [removeListener()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_removeListener)
### [setCustomId()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setCustomId)
### [setDisabled()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setDisabled)
### [setEmoji()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setEmoji)
### [setLabel()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setLabel)
### [setStyle()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setStyle)
### [setURL()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#method_setUrl)

## [Styles](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Button.html#constants)
### STYLE_DANGER
### STYLE_LINK
### STYLE_PRIMARY
### STYLE_SECONDARY
### STYLE_SUCCESS

***

## Create a message with a button
For this it is mandatory to use the [ActionRow](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html) class.

To send a [Message](https://github.com/discord-php/DiscordPHP/wiki/Message) you must have the [Channel](https://github.com/discord-php/DiscordPHP/wiki/Channel) object!

Create a button with a text
```php
// REMEMBER THIS -> Discord\Builders\Components\ActionRow
// First we create a MessageBuilder
$builder = MessageBuilder::new();
// Now we create an actionRow instance
$action = ActionRow::new()
// Let's create the button
$button = Button::new(Button::STYLE_PRIMARY)->setLabel('Click me!')->setListener(function (Interaction $interaction) {
  // CODE...
  $interaction->respondWithMessage(MessageBuilder::new()->setContent("{$interaction->user} You clicked the button!"));
}, $discord);
$channel->sendMessage($builder->addComponent($action->addComponent($button)))->then(function (Message $message) {
  echo "Message sent in the channel {$message->channel->id}";
});
