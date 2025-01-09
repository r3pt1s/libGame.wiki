## Initialization

To start using this library, you need to initialize it correctly.
```php
<?php

namespace libGame\example;

use pocketmine\plugin\PluginBase;
use r3pt1s\game\arena\Arena;
use r3pt1s\game\Game;
use r3pt1s\game\libGame;

final class MyClass extends PluginBase {

    protected function onEnable(): void {
        libGame::init($this);
    }
}
```

