Messages are part of [Channel](Channel) (Text Channel or Direct Message)

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Message.html)

### getLinkAttribute
### reply
### crosspost
### delayedReply
### delayedDelete
### react
### deleteReaction
### delete
### createReactionCollector
### addEmbed
### getCreatableAttributes
### getUpdatableAttributes
### getRepositoryAttributes

## [Events](//discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_MESSAGES` intent for guild, or `DIRECT_MESSAGES` intent for direct message
### MESSAGE_CREATE
### MESSAGE_DELETE
### MESSAGE_UPDATE
### MESSAGE_DELETE_BULK

Requires `GUILD_MESSAGE_REACTIONS` intent for guild, or `DIRECT_MESSAGE_REACTIONS` intent for direct message
### MESSAGE_REACTION_ADD
### MESSAGE_REACTION_REMOVE
### MESSAGE_REACTION_REMOVE_ALL
### MESSAGE_REACTION_REMOVE_EMOJI

***

## Get a specific Message
You must first get the [Channel](Channel) object to use the code below. Change `123123123123123123` below with the Message ID you want to retrieve

Cached:
```php
$message = $channel->messages->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$channel->messages->fetch('123123123123123123')->done(function (Message $message) {
    // ...
});
```