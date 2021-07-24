Guilds are known as 'Discord Servers' in the Discord application.

## Methods

### getInvites
`getInvites(): Promise(Collection[Invite])`

Retrieves a list of invites in the guild. Returns a collection of invites in a promise.

### unban
`unban(User|string $user)`

Unbans a member. Alias for `$guild->bans->unban($user)`

### getVoiceRegions
`getVoiceRegions(): Promise(Collection[object])`

Retrieves a list of valid voice regions. Returns a collection of objects describing voice regions in a promise.

### createRole
`createRole(array $data): Promise(Role)`

Creates a role in the guild with a given array of attributes. Returns the created role in a promise.

### transferOwnership
`transferOwnership(Member|snowflake $member): Promise`

Transfers the ownership of the guild to another member. The bot must be the owner of the guild. Returns a promise with no data.

## Repositories

> `$guild->roles: Role[]`
> `$guild->channels: Channel[]`
> `$guild->members: Member[]`
> `$guild->invites: Invite[]`
> `$guild->bans: Ban[]`
> `$guild->emojis: Emoji[]`

***

## Get a specific Guild
Change '123123123123123123' with the Guild ID you want to retrieve.

Cached:
```php
$guild = $discord->guilds->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$discord->guilds->fetch('123123123123123123')->done(function (Guild $guild) {
    // ...
});
```