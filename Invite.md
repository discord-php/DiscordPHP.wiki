Invites are part of [Guild](Guild) (Server).

An invite to a Channel and Guild.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Invite.html)

### accept
### getCreatableAttributes
### getRepositoryAttributes

## [Events](//discord-php.github.io/DiscordPHP/#events)

Requires `GUILD_INVITES` intent
### INVITE_CREATE
### INVITE_DELETE

***

## Create a Text Channel in the Guild

Your BOT must have `create_instant_invite` permission

You must first get the [Channel](Channel) object to use the code below

Create an `$invite` to `$channel` with topic 60 seconds expiry and 5 limits:
```php
$channel->createInvite([
    'max_age' => 60, // 1 minute
    'max_uses' => 5, // 5 uses
])->done(function (Invite $invite) {
    // ...
});
```

## Get Invites of a Channel

You must first get the [Channel](Channel) object to use the code below.

Get all `$invites` to `$channel`:
```php
$channel->getInvites()->done(function (Collection $invites) {
    foreach ($invites as $invite) {
        // ...
    }
});
```

## Get a Specific Invite in a Guild

You must first get the [Guild](Guild) object to use the code below. Change `abcdef` below with the Invite code you want to retrieve

Cached:
```php
$invite = $guild->invites->get('code', 'abcdef');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->invites->fetch('abcdef')->done(function (Invite $invite) {
    // ...
});
```