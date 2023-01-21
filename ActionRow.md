ActionRows are part of [Component](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-Component.html).
```php
use Discord\Builders\Components\ActionRow
```

## [Methods](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#methods)
### [new()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#method_new)
### [addComponent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#method_addComponent)
### [removeComponent()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#method_removeComponent)
### [getComponents()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#method_getComponents)
### [clearComponents()](https://discord-php.github.io/DiscordPHP/classes/Discord-Builders-Components-ActionRow.html#method_clearComponents)

***
## Add a component
Attention! To use this method you must have the Component object!

```php
$action = ActionRow::new()->addComponent($component);
```