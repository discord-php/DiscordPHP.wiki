Emoji are part of [Guild](Guild) (Server). See [Reaction](Reaction) for Emoji react on a [Message](Message).

An emoji object represents a custom emoji.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Emoji.html)

### toReactionString
### getRepositoryAttributes

## [Events](//http://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_EMOJIS` intent
### GUILD_EMOJIS_UPDATE

***

## Get a Specific Emoji

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Emoji ID you want to retrieve

Cached:
```php
$emoji = $guild->emojis->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->emojis->fetch('123123123123123123')->done(function (Emoji $emoji) {
    // ...
});