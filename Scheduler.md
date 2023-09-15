# 遅延処理
```php
/** @var PluginBase $pluginBase */
/** @var Player $player */

$delay = 2*20; // 2秒
$pluginBase->getScheduler()->scheduleDelayedTask(new ClosureTask(
    function () use ($player) {
        if (!$player->isConnected()) return;
        $player->sendMessage("2s passed!!");
    }
));
```

# 繰り返し処理
```php
/** @var PluginBase $pluginBase */
/** @var Player $player */

$time = 0;
$period = 1*20; // 1秒ごと
$pluginBase->getScheduler()->scheduleRepeatingTask(new ClosureTask(
    function () use ($player, &$time) {
        if (!$player->isConnected()) return;
        $player->sendTip($time . "passed");
        ++$time;
    }
));
```