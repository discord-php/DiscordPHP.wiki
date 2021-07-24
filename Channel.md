Channels can be either part of [Guild](Guild) (Server), [Group](Group) Channel (Group Direct Message), [User](User) Private Channel (Direct Message).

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

***

## Creating a Text Channel in the Guild
Your BOT must have permission `manage_channels` in the server

```php
$newchannel = $guild->create([
    'name' => 'mychannel'
    'topic' => 'topic of my channel'
    'nsfw' => false,
]);

$guild->save($newchannel)->done(function (Channel $channel) {
    echo 'Created a new text channel - ID: ', $channel->id;
});
```

## Get a specific Channel
You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Channel ID you want to retrieve.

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

## Sending a Message to a Text Channel
```php
$channel->sendMessage('Hello world!');
```