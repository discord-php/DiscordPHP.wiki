Class dedicated to composing messages.
```php
use Discord\Builders\MessageBuilder;
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#methods)
### [addAttachment()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addAttachment)
### [addComponent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addComponent)
### [addEmbed()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addEmbed)
### [addFile()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addFile)
### [addFileFromContent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addFileFromContent)
### [addSticker()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_addSticker)
### [clearAttachments()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_clearAttachments)
### [clearFiles()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_clearFiles)
### [getAttachments()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_getAttachments)
### [getComponents()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_getComponents)
### [getStickers()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_getStickers)
### [getTts()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_getTts)
### [new()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_new)
### [numFiles()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_numFiles)
### [removeComponent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_removeComponent)
### [removeSticker()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_removeSticker)
### [setAllowedMentions()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setAllowedMentions)
### [setComponent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setComponents)
### [setContent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setContent)
### [setEmbeds()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setEmbeds)
### [setNonce()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setNonce)
### [setReplyTo()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setReplyTo)
### [setStickers()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setStickers)
### [setTts()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html#method_setTts)

***

## Create a message with a webhook
To send a [Message](https://github.com/discord-php/DiscordPHP/wiki/Message) you must have the [Channel](https://github.com/discord-php/DiscordPHP/wiki/Channel) object and, in this case, the [Embed](Embed) object!

```php
$embed = $discord->factory(Embed::class)->setDescription('oh no an embed!');
$channel->sendMessage(MessageBuilder::new()->addEmbed($embed));
```