Reactions are part of [Message](Message).

```php
use Discord\Parts\Channel\Reaction;
```

Represents a reaction to a message by members(s).

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Reaction.html#methods)

### [getAllUsers()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Reaction.html#method_getAllUsers)
### [getUsers()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Reaction.html#method_getUsers)
### [isPartial()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Reaction.html#method_isPartial)

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_MESSAGE_REACTIONS` intent for guild, or `DIRECT_MESSAGE_REACTIONS` intent for direct message
### MESSAGE_REACTION_ADD
### MESSAGE_REACTION_REMOVE
### MESSAGE_REACTION_REMOVE_ALL
### MESSAGE_REACTION_REMOVE_EMOJI

***

## React to a message

Your BOT must have `add_reactions` permission

You must first get the [Message](Message) object to use the code below

Adds a reaction `$emoji` to the `$message`:
```php
$message->react($emoji)->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#create-reaction

Or with Unicode Emoji:
```php
$message->react('😀')->done(function () {
    // ...
});
```

Or with Custom Emoji:
```php
$message->react(':michael:251127796439449631')->done(function () {
    // ...
});
```

## Delete Reaction(s) from a Message

Your BOT must have `manage_messages` permission (except `REACT_DELETE_ME`)

You must first get the [Message](Message) object to use the code below

### Delete all reactions
(e.g. delete all ~~[😀1][❤️2]~~)
```php
$message->deleteReaction(Message::REACT_DELETE_ALL)->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#delete-all-reactions


### Delete reaction by current user
(e.g. the bot reacted 😀 so **[😀4]** becomes [😀3]):
```php
$message->deleteReaction(Message::REACT_DELETE_ME, $emoji)->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#delete-own-reaction


### Delete reaction by another user
(e.g. an user reacted 😀 so [😀2] becomes [😀1]), change `123123123123123123` with User ID:
```php
$message->deleteReaction(Message::REACT_DELETE_ID, $emoji, '123123123123123123')->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#delete-user-reaction


### Delete all reactions of one emoji
(e.g. deleting 😂 from [😀1]~~[😂4]~~[❤️2] becomes [😀1][❤️2])
```php
$message->deleteReaction(Message::REACT_DELETE_EMOJI, $emoji)->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#delete-all-reactions-for-emoji

## Get a Specific Reaction

You must first get the [Message](Message) object to use the code below. Change `😀` below with the emoji you want to retrieve

Cached, synchronous:
```php
$reaction = $message->reactions->get('id', '😀');
```

If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$message->reactions->fetch('😀')->done(function (Reaction $reactions) {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#get-reactions