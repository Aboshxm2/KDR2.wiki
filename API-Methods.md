## Api::getAll(string $playerName, \Closure $then): void
Get all player data (kills, deaths, killstreak).
```php
use Aboshxm2\KDR2\Api;

Api:getAll($playerName, function(int $kills, int $deaths, int $killstreak): void {
  // ...
});
```
## Api:setAll(string $playerName, int $kills, int $deaths, int $killstreak): void
Set all player data (kills, deaths, killstreak).
```php
use Aboshxm2\KDR2\Api;

Api::setAll($playerName, $kills, $deaths, $killstreak);
```