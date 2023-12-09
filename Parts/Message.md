Messages are part of [Channel](Channel) (Text Channel or Direct Message)

```php
use Discord\Parts\Channel\Message;
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#methods)

### [addEmbed()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_addEmbed)
### [createReactionCollector()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_createReactionCollector)
### [crosspost()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_crosspost)
### [delayedDelete()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_delayedDelete)
### [delayedReply()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_delayedReply)
### [delete()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_delete)
### [deleteReaction()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_deleteReaction)
### [edit()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_edit)
### [fetch()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Part.html#method_fetch)
### [fill()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Part.html#method_fill)
### [react()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_react)
### [reply()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_reply)
### [startThread()](https://discord-php.github.io/DiscordPHP/classes/Discord-Parts-Channel-Message.html#method_startThread)

## Repositories
* [ReactionRepository](Reaction) `$message->reactions`

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_MESSAGES` intent for guild, or `DIRECT_MESSAGES` intent for direct message
### MESSAGE_CREATE
### MESSAGE_DELETE
### MESSAGE_UPDATE
### MESSAGE_DELETE_BULK

***

## Get a specific Message

You must first get the [Channel](Channel) object to use the code below. Change `123123123123123123` below with the Message ID you want to retrieve

Cached, synchrounous:
```php
$message = $channel->messages->get('id', '123123123123123123');
```

Message can be also retrieved from related objects:
* [Message](Message) `$reply = $message->referenced_message;` reply referenced to the message
* [Reaction](Reaction) `$message = $reaction->message;` message where the reaction is part of


If the code above returns `null`, you may need to fetch it first (Promise, asynchrounous):
```php
$channel->messages->fetch('123123123123123123')->then(function (Message $message) {
    // ...
})->done();
```
https://discord.com/developers/docs/resources/channel#get-channel-message

## Delete a message

You must first get the [Message](Message) object to use the code below.
```php
$message->delete()->then(function (Message $message) {
  // ...
})->done();
```

## Edit a message

You must first get the [Message](Message) object to use the code below.
You also need the [MessageBuilder](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-MessageBuilder.html) to create a message.

```php
$message->edit(MessageBuilder::new()->setContent('new message content!'))->then(function (Message $message) {
  // ...
})->done();
```