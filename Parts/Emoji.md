Emojis are part of [Guild](Guild) (Server). See [Reaction](Reaction) for Emoji react on a [Message](Message).

```php
use Discord\Parts\Guild\Emoji;
```

An emoji object represents a custom emoji.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Emoji.html#methods)

### [toReactionString()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Emoji.html#method_toReactionString)

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_EMOJIS` intent
### GUILD_EMOJIS_UPDATE

***

## Get a Specific Emoji

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Emoji ID you want to retrieve

Cached, synchronous:
```php
$emoji = $guild->emojis->get('id', '123123123123123123');
```

Emoji can be also retrieved from related objects:
* [Activity](Activity) `$emoji = $activity->emoji;` emoji of the activity
* [Reaction](Reaction) `$emoji = $reaction->emoji;` emoji of the reaction


If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$guild->emojis->fetch('123123123123123123')->done(function (Emoji $emoji) {
    // ...
});
```
https://discord.com/developers/docs/resources/emoji#get-guild-emoji