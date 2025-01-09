## Game Class
To enhance customization, you can create a custom `Game` class to create games even better!
```php
<?php

namespace libGame\example;

use r3pt1s\game\arena\Arena;
use r3pt1s\game\Game;
use r3pt1s\game\GameListener;

final class MyGame extends Game {

    public function __construct(array $players, Arena $arena, ?GameListener $gameListener = null) {
        parent::__construct($players, $arena, $gameListener);
        # do stuff you need to do in here
    }
}
```

## Game Creation
### Game Creation Handler
To actually use this custom Game class, we need to customize the `GameCreationHandler` too!
This can be easily done in the `onEnable()` of your plugin!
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
            ->setGameCreationHandler(function (array $players, Arena $arena): Game { # You can use any parameters here as long as you provide them when creating a game
                # If you have to, copy worlds or do stuff you need to do before creating the Game instance
                return new MyGame($players, $arena);
            })
            ->setArenaProvider(new JSONArenaProvider()); # Your ArenaProvider that you have already been setting up
    }
}
```

### Game Creation
To create a game, just use the `startGame()` method!
```php
# $name can be anything
libGame::get()->createGame($name);
```
### Game Removal
To remove a game, just use the `removeGame()` method!!
```php
# $game = Game instance
libGame::get()->removeGame($game);
```

## Game Listener
To record player actions and actually have fun while playing, we need to use the Game Listener (or at least we can use it).
To use the GameListener, you need to create your own class inheriting from the `GameListener` object.
### MyGameListener
```php
<?php

namespace libGame\example;

use pocketmine\event\EventPriority;
use r3pt1s\game\GameListener;

final class MyGameListener extends GameListener {

    public function __construct() {
        parent::__construct();
        # Listen to more events if needed
        $this->listen(YourEvent::class, function (YourEvent $event): void {
            # Your code
        }, EventPriority::HIGHEST);
    }
}
```

### Register the Listener
And to actually "register" it now, you have to modify the `GameCreationHandler` again by doing this:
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
            ->setGameCreationHandler(function (array $players, Arena $arena): Game { # You can use any parameters here as long as you provide them when creating a game
                # If you have to, copy worlds or do stuff you need to do before creating the Game instance
                return new MyGame($players, $arena, new MyGameListener());
            })
            ->setArenaProvider(new JSONArenaProvider()); # Your ArenaProvider that you have already been setting up
    }
}
```

## Game Storage
In the `GameStorage` you can store game-related things e.g. speeds of spawners which you can retrieve anytime.
You can access it everytime you have the `Game` instance.
```php
<?php

namespace libGame\example;

use r3pt1s\game\arena\Arena;
use r3pt1s\game\Game;
use r3pt1s\game\GameListener;

final class MyGame extends Game {

    public function __construct(array $players, Arena $arena, ?GameListener $gameListener = null) {
        parent::__construct($players, $arena, $gameListener);
        # do stuff you need to do in here
        $this->getGameStorage()->set("amount", 10);
    }
    
    public function getAmount(): int {
        return $this->getGameStorage()->get("amount");
    }
}
```

## Game States
### Game State List
Game states are used to describe the game`s current state.
The library currently offers 
- `WAITING` (Waiting for more players)
- `STARTING` (About to start the game)
- `IN_GAME` (Currently mid-game)
- `ENDING` (The game has ended)

### Game State Handlers
The library also offers handlers that are being executed when the current state of the game changes.
```php
<?php

namespace libGame\example;

use r3pt1s\game\arena\Arena;
use r3pt1s\game\Game;
use r3pt1s\game\GameListener;
use r3pt1s\game\state\GameState;

final class MyGame extends Game {

    public function __construct(string $name, array $players, Arena $arena, ?GameListener $gameListener = null) {
        parent::__construct($name, $players, $arena, $gameListener);
        $this->getGameStorage()->set("amount", 10);
        $this->gameStateHandler->addHandler(GameState::WAITING(), function (): void {
            # Your code
        });
    }

    public function getAmount(): int {
        return $this->getGameStorage()->get("amount");
    }
}
```

## Game Tick
There is a `GameTick` object which is just a holder for the tick where the game's state was set to `IN_GAME`.
With the `GameTick` you can retrieve the seconds that were going by since the start of the game.
```php
$secondsPassed = $game->getGameTick()->getSeconds();
$minutesPassed = $game->getGameTick()->getMinutes();
$hoursPassed = $game->getGameTick()->getHours();
```

## Teams
### Team Management
You can register or unregister a team using the `TeamManager`.
<details>
<summary>Registration</summary>
<br>

```php
libGame::get()->getTeamManager()->registerTeam(new Team($name, $maxPlayers, $extraData));
```
</details>

<details>
<summary>Unregister</summary>
<br>

```php
libGame::get()->getTeamManager()->unregisterTeam($team);
```
</details>

<details>
<summary>Get a Team</summary>
<br>

```php
$team = libGame::get()->getTeamManager()->getTeam($name);
```
</details>

### Players & Teams
<h3>NOTE: There is currently no way to do teams per games, teams are only used globally.</h3>
<details>
<summary>Get the Team</summary>
<br>

```php
$team = libGame::get()->getTeamManager()->getTeam($playerObject);
```
</details>

<details>
<summary>Adding to a team</summary>
<br>

```php
$team->addPlayer($player);
```
</details>

<details>
<summary>Removing from team</summary>
<br>

```php
$team->removePlayer($player);
```
</details>