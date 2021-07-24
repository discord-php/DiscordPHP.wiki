Roles are part of [Guild](Guild) (Server). See [Overwrite](overwrite) for specific channel role permission.

## [Methods](//discord-php.github.io/DiscordPHP/reference/classes/Discord-Parts-Guild-Role.html)

### setColor
### getCreatableAttributes
### getUpdatableAttributes
### getRepositoryAttributes

***

## Creating a Role in the Guild
Your BOT must have permission `manage_roles` in the server

```php
$guild->createRole([
    'name' => 'New Role',
    'color' => 0xFFFFFF,
])->done(function (Role $role) {
    echo 'Created a new role - ID:', $role->id;
});
```

## Get a specific Role
You must first get the [Guild](Guild) object to use the code below. Change `123123123123123123` below with the Role ID you want to retrieve.

Cached:
```php
$role = $guild->roles->get('id', '123123123123123123');
```

If the code above returns `null`, you may need to fetch it first:
```php
$guild->roles->fetch('123123123123123123')->done(function (Role $role) {
    // ...
});
```