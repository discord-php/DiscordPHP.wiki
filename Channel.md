Channels can be either part of [Guild](Guild) (Server), [Group](Group) Channel (Group Direct Message), [User](User) Private Channel (Direct Message).

A Channel can be either a text or voice channel on a Discord guild.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Channel-Channel.html)

### getPinnedMessages
### setPermissions
### setOverwrite
### getMessage
### moveMember
### muteMember
### unmuteMember
### createInvite
### deleteMessages
### limitDelete
### getMessageHistory
### pinMessage
### unpinMessage
### getInvites
### sendMessage
### editMessage
### sendEmbed
### sendFile
### broadcastTyping
### createMessageCollector
### allowText
### allowVoice
### getCreatableAttributes
### getUpdatableAttributes
### getRepositoryAttributes

## [Repositories](//discord-php.github.io/DiscordPHP/reference/namespaces/discord-repository-channel.html)

### [InviteRepository](Invite)

### [MessageRepository](Message)

Only in Text Channels
> `$channel->messages: Message[]`

### [OverwriteRepository](Overwrite)

> `$channel->overwrites: Overwrite[]`

### [ReactionRepository](Reaction)

### [ThreadRepository](Thread)

Incoming in v7

### [WebhookRepository](Webhook)

> `$channel->webhooks: Webhook[]`

### [VoiceMemberRepository as MemberRepository](Member)

Only in Voice Channels
> `$channel->members: Member[]`

## [Events](//discord-php.github.io/DiscordPHP/#events)

Requires `Guild` [discord intent](Intent)
### CHANNEL_CREATE
### CHANNEL_DELETE
### CHANNEL_UPDATE
### CHANNEL_PINS_UPDATE

***

## Create a Text Channel in the Guild

Your BOT must have `manage_channels` guild permission

You must first get the [Guild](Guild) object to use the code below

Create a text channel _#mychannel_ with topic "_Welcome to my channel!_" with NSFW off:
```php
$newchannel = $guild->create([
    'name' => 'mychannel',
    'type' => Channel::TYPE_TEXT,
    'topic' => 'Welcome to my channel!',
    'nsfw' => false
]);

$guild->save($newchannel)->done(function (Channel $channel) {
    echo 'Created a new text channel - ID: ', $channel->id;
});
```

## Get a Specific Channel

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Channel ID you want to retrieve

Cached:
```php
$channel = $guild->channels->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->channels->fetch('123123123123123123')->done(function (Channel $channel) {
    // ...
});
```

## Send a Message to a Text Channel

Your BOT must have `send_messages` channel permission

Send "_Hello world!_" to the `$channel`:
```php
$channel->sendMessage('Hello world!');
```

## Move a Member to a Voice Channel

Your BOT must have `move_members` channel permission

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

## Set Permissions of a Member in a Channel

Your BOT must have `manage_channels` [permission](Permission)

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