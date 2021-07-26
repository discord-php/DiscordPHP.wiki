Overwrites are be part of [Channel](Channel).

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Overwrite.html)

### getUpdatableAttributes
### getRepositoryAttributes

## [Events](//discord-php.github.io/DiscordPHP/#events)

Requires `GUILD` intent
### CHANNEL_CREATE
### CHANNEL_DELETE
### CHANNEL_UPDATE
### CHANNEL_PINS_UPDATE

***

## Get a Specific Overwrite

Your BOT must have `manage_roles` permission

You must first get the [Channel](Channel) object to use the code below. Change `123123123123123123` below with the User ID or Role ID

Cached:
```php
$overwrite = $channel->overwrites->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$channel->overwrites->fetch('123123123123123123')->done(function (Overwrite $overwrite) {
    // ...
});
```

## Set Overwrite Permissions of a Member in a Channel

Your BOT must have `manage_channels` permission

You must first get the [Channel](Channel) object and the [Member](Member) object to use the code below

Set `$member` permission in the `$channel` to allow send messages, attach files, but deny add reaction:
```php
$allow = new ChannelPermission($discord, [
    'send_messages' => true,
    'attach_files' => true,
]);

$deny = new ChannelPermission($discord, [
    'add_reactions' => true,
]);

$overwrite = $channel->overwrites->create([
    'allow' => $allow,
    'deny' => $deny,
]);

// Member can send messages and attach files,
// but can't add reactions to message.
$channel->setOverwrite($member, $overwrite)->done(function () {
    // ...
});
```