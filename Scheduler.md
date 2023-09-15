# 利用上の注意
スケジューラーを用いた遅延処理や繰り返し処理の中では全てのオブジェクトが初期化されていないかなどを確認する必要があります。  
これをしないと、サーバーがクラッシュする原因になります。
例えばプレイヤーで考えたとき、その処理に達したときにログアウトしていた場合、Nullに対してsendMessageなどを行うことになってしまうため。
```php
if ($player->isOnline()) {
    // 鯖にいる
}

if (!$entity->isFlaggedForDespawn()) {
    // まだ生きている
}
```

# 遅延処理
```php
/** @var PluginBase $pluginBase */
/** @var Player $player */

$delay = 2*20; // 2秒
$pluginBase->getScheduler()->scheduleDelayedTask(new ClosureTask(
    function () use ($player) {
        if (!$player->isOnline()) return;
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
        if (!$player->isOnline()) return;
        $player->sendTip($time . "passed");
        ++$time;
    }
));
```