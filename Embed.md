Embeds are part of [Parts](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Part.html).
```php
use Discord\Parts\Embed\Embed;
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#methods)
### [addField()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_addField)
### [addFieldValues()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_addFieldValues)
### [fetch()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Part.html#method_fetch)
### [setAuthor()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setAuthor)
### [setColor()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setColor)
### [setDescription()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setDescription)
### [setFooter()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setFooter)
### [setImage()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setImage)
### [setThumbnail()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setThumbnail)
### [setTimestamp()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setTimestamp)
### [setTitle()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setTitle)
### [setType()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setType)
### [setURL()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#method_setURL)

## [Types](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Embed.html#constants)
### TYPE_ARTICLE
### TYPE_GIFV
### TYPE_IMAGE
### TYPE_LINK
### TYPE_RICH
### TYPE_VIDEO

## Repositories
### `$embed->author` [Author](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Author.html)
### `$embed->fields` [Collection](https://discord-php.github.io/DiscordPHP/classes/Discord-Helpers-Collection.html)
### `$embed->footer` [Footer](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Footer.html)
### `$embed->image` [Image](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Image.html)
### `$embed->video` [Video](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Embed-Video.html)

***

## Create an embed and send in a channel
To send a [Message](https://github.com/discord-php/DiscordPHP/wiki/Message) you must have the [Channel](https://github.com/discord-php/DiscordPHP/wiki/Channel) object!

```php
$embed = $discord->factory(Embed::class);
$embed->setTitle('Hello')
      ->setDescription('My name is DiscordPHP');
$channel->sendMessage(MessageBuilder::new()->setEmbed($embed));
```