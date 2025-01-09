To load, save and create arenas for your players, you need a custom ArenaProvider and an Arena object.
First, we create a new Arena object.

## Arena Object

```php
<?php

namespace libGame\example;

use pocketmine\Server;
use pocketmine\world\World;
use r3pt1s\game\arena\Arena;

final class MyArena extends Arena {

    public function __construct(
        string $name,
        private readonly World $world
    ) {
        parent::__construct($name);
    }

    public function toArray(): array {
        return [
            "name" => $this->name,
            "world" => $this->world->getFolderName()
        ];
    }

    public static function fromArray(array $data): ?MyArena {
        if (isset($data["world"], $data["name"])) {
            if (($world = Server::getInstance()->getWorldManager()->getworld($data["world"])) instanceof World) {
                return new self($data["name"], $world);
            }
        }
        return null;
    }
}
```

## Arena Provider
To store and load arenas, we have to create a provider now.

```php
<?php

namespace libGame\example;

use GlobalLogger;
use pocketmine\promise\Promise;
use pocketmine\promise\PromiseResolver;
use pocketmine\utils\Config;
use r3pt1s\game\arena\Arena;
use r3pt1s\game\arena\IArenaProvider;

final class JSONArenaProvider implements IArenaProvider {

    private Config $config;

    public function __construct() {
        $this->config = new Config("/your/path/arenas.json", Config::JSON);
    }

    public function load(): Promise {
        $resolver = new PromiseResolver();
        $arenas = [];

        foreach ($this->all() as $value) {
            if (($value = MyArena::fromArray($value)) !== null) $arenas[$value->getName()] = $value;
        }

        $resolver->resolve($arenas);
        return $resolver->getPromise();
    }

    public function add(array $arenaData): void {
        $this->config->set($arenaData["name"], $arenaData);
        try {
            $this->config->save();
        } catch (\JsonException $e) {
            GlobalLogger::get()->logException($e);
        }
    }

    public function remove(string $name): void {
        $this->config->remove($name);
        try {
            $this->config->save();
        } catch (\JsonException $e) {
            GlobalLogger::get()->logException($e);
        }
    }

    public function exists(string $name): bool {
        return $this->config->exists($name);
    }

    public function get(string $name): ?Arena {
        return MyArena::fromArray($this->config->get($name, []));
    }

    public function all(): array {
        return $this->config->getAll();
    }
}
```

## Registering Provider

To make this work, we have to register the ArenaProvider with the following code inside your `onEnable()`:
```php
<?php

namespace libGame\example;

use pocketmine\plugin\PluginBase;
use r3pt1s\game\arena\Arena;
use r3pt1s\game\Game;
use r3pt1s\game\libGame;

final class MyClass extends PluginBase {

    protected function onEnable(): void {
        libGame::init($this)
            ->setArenaProvider(new JSONArenaProvider()); # Your ArenaProvider for saving and loading arenas
    }
}
```

Great! Now you can implement ways to create and remove arenas!