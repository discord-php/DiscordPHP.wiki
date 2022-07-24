Channels can be either part of [Guild](Guild) (Server), Group Channel (Group Direct Message), [User](User) Private Channel (Direct Message).

```php
use Discord\Parts\Channel\Channel;
```

A Channel can be either a text or voice channel on a Discord guild.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#methods)

### [allowText()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_allowText)
### [allowVoice()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_allowVoice)
### [broadcastTyping()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_broadcastTyping)
### [createInvite()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_createInvite)
### [createMessageCollector()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_createMessageCollector)
### [deleteMessages()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_deleteMessages)
### [editMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_editMessage)
### [getInvites()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_getInvites)
### [getMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_getMessage)
### [getMessageHistory()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_getMessageHistory)
### [getPinnedMessages()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_getPinnedMessages)
### [limitDelete()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_limitDelete)
### [moveMember()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_moveMember)
### [muteMember()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_muteMember)
### [pinMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_pinMessage)
### [sendEmbed()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_sendEmbed)
### [sendFile()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_sendFile)
### [sendMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_sendMessage)
### [setOverwrite()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_setOverwrite)
### [setPermissions()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_setPermissions)
### [unmuteMember()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_unmuteMember)
### [unpinMessage()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html#method_unpinMessage)

## [Repositories](https://discord-php.github.io/DiscordPHP/reference/namespaces/discord-repository-channel.html)

* [MessageRepository](Message) Only in Text Channels `$channel->messages`
* [OverwriteRepository](Overwrite) `$channel->overwrites`
* [ThreadRepository](Thread) _Incoming in v7_
* [WebhookRepository](Webhook) `$channel->webhooks`
* [VoiceMemberRepository as MemberRepository](Member) Only in Voice Channels `$channel->members`

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILD` intent
### CHANNEL_CREATE
### CHANNEL_DELETE
### CHANNEL_UPDATE
### CHANNEL_PINS_UPDATE

***

## Create a Text Channel in the Guild

Your BOT must have `manage_channels` permission

You must first get the [Guild](Guild) object to use the code below

Create a text channel _#mychannel_ with topic "_Welcome to my channel!_" with NSFW off:
```php
$newchannel = $guild->channels->create([
    'name' => 'mychannel',
    // All other options are optional
    'type' => Channel::TYPE_TEXT,
    'topic' => 'Welcome to my channel!',
    'nsfw' => false,
    // more options in Docs
]);

$guild->channels->save($newchannel)->done(function (Channel $channel) {
    echo 'Created a new text channel - ID: ', $channel->id;
});
```
https://discord.com/developers/docs/resources/guild#create-guild-channel

## Get a Specific Channel

Change `123123123123123123` below with the Channel ID you want to retrieve

Cached, synchronous:
```php
$channel = $discord->getChannel('123123123123123123');
```

You must first get the [Guild](Guild) object to use the code below

Cached, synchronous:
```php
$channel = $guild->channels->get('id', '123123123123123123');
```

Channel can be also retrieved from related objects:
* [Message](Message) `$channel = $message->channel;` channel where the message is on
* [Invite](Invite) `$channel = $invite->channel;` channel where the invite is made for
* [Webhook](Webhook) `$channel = $webhook->channel;` channel where the webhook belongs to


If the code above returns `null`, you may need to fetch it first (Promise, asynchronous):
```php
$guild->channels->fetch('123123123123123123')->done(function (Channel $channel) {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#get-channel

## Send a Message to a Text Channel

Your BOT must have `send_messages` permission

Send "_Hello world!_" to the `$channel`:
```php
$channel->sendMessage('Hello world!');
```
https://discord.com/developers/docs/resources/channel#create-message

## Move a Member to a Voice Channel

Your BOT must have `move_members` permission

You must first get the [Member](Member) object to use the code below

Move the `$member` to the `$channel`:
```php
$channel->moveMember($member)->done(function () {
    // ...
});
```

Or, change `123123123123123123` below with the Member ID:
```php
$channel->moveMember('123123123123123123')->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/guild#modify-guild-member

## Set Permissions of a Member in a Channel

Your BOT must have `manage_roles` permission

You must first get the [Member](Member) object to use the code below

Set `$member` permission in the `$channel` to allow send messages, attach files, but deny add reaction:
```php
$channel->setPermissions($member, [
    'send_messages',
    'attach_files',
], [
    'add_reactions',
])->done(function () {
    // ...
});
```
https://discord.com/developers/docs/resources/channel#edit-channel-permissions

## Update a Channel
You can update channel properties like the name, topic, nsfw, slowmode, etc

Your BOT must have `manage_channels` permission

You must first get the [Guild](Guild) and the [Channel](#get-a-specific-channel) object to use the code below

Rename a text channel to __#mycoolchannel__:
```php
$myChannel = $guild->channels->get('123123123123123123');

$myChannel->name = 'mycoolchannel';

$guild->channels->save($myChannel)->done(function (Channel $channel) {
    echo 'Renamed my channel to: ', $channel->name;
});
```
https://discord.com/developers/docs/resources/channel#modify-channel

## Delete a Channel
Your BOT must have `manage_channels` permission

You must first get the [Guild](Guild) object to use the code below. You can either use the [Channel](Channel) object or the snowflake ID

```php
$guild->channels->delete('123123123123123123')->done(function (Channel $channel) {
    echo 'Deleted channel: ', $channel->name;
});
```
https://discord.com/developers/docs/resources/channel#deleteclose-channel