Roles are part of [Guild](Guild) (Server). See [Overwrite](overwrite) for specific channel role permission.

```php
use Discord\Parts\Guild\Role;
```

A role defines permissions for the guild. Members can be added to the role. The role belongs to a guild.

## [Methods](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Role.html#methods)

### [setColor()](https://discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Role.html#method_setColor)

## [Events](https://discord-php.github.io/DiscordPHP/#events)

Requires `GUILDS` [discord intent](Intent)
### GUILD_ROLE_CREATE
### GUILD_ROLE_UPDATE
### GUILD_ROLE_DELETE

***

## Create a Role in the Guild

Your BOT must have `manage_roles` permission

You must first get the [Guild](Guild) object to use the code below

Create a role named "_New Role_" with pink color, hoisted, and mentionable:
```php
$guild->createRole([
    // All options are optional
    'name' => 'New Role',
    'color' => 0xFF00FF,
    'hoist' => true,
    'mentionable' => true,
    // More options in Docs
])->done(function (Role $role) {
    echo 'Created a new role - ID:', $role->id;
});
```

https://discord.com/developers/docs/resources/guild#create-guild-role

## Get a Specific Role

You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Role ID you want to retrieve

Cached, synchronous:
```php
$role = $guild->roles->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to freshen the `RoleRepository` first (Promise, asynchronous):
```php
$guild->roles->freshen()->done(function (RoleRepository $role) {
    $role = $guild->roles->get('id', '123123123123123123');
});
```

## Add a Member to the Role

Your BOT must have `manage_roles` permission

You must first get the [Member](Member) object to use the code below

Add the `$member` to the `$role`:
```php
$member->addRole($role)->done(function () {
    // ...
});
```

Or, change `123123123123123123` below with the Role ID:
```php
$member->addRole('123123123123123123')->done(function () {
    // ...
});
```

https://discord.com/developers/docs/resources/guild#add-guild-member-role

## Remove a Member from the Role

Your BOT must have `manage_roles` permission

You must first get the [Member](Member) object to use the code below

Remove the `$member` from the `$role`:
```php
$member->removeRole($role)->done(function () {
    // ...
});
```

Or, change `123123123123123123` below with the Role ID:
```php
$member->removeRole('123123123123123123')->done(function () {
    // ...
});
```

https://discord.com/developers/docs/resources/guild#remove-guild-member-role