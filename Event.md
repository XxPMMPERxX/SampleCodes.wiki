# Player関係
## PlayerInteractEvent
### 看板エディタが開くのを回避する
```php
use pocketmine\block\BaseSign;

public function onPlayerInteract(PlayerInteractEvent $event) : void {
    $block = $event->getBlock();
    if ($block instanceof BaseSign) {
        $event->cancel();
    }
}
```

# Block関係
## BlockPlaceEvent
### 設置したブロックの情報を取得
```php
public function onBlockPlace(BlockPlaceEvent $event) : void {
    foreach ($event->getTransaction()->getBlocks() as [$x, $y, $z, $block]) {
        // コード
    }
}
```

# Entity関係
## EntityDamageByEntityEvent
### 攻撃者と被攻撃者がプレイヤーかどうかを判定する
```php
public function onEntityDamageByEntity(EntityDamageByEntityEvent $event) : void {
    $damager = $event->getDamager();
    $entity = $event->getEntity();
    if ($damager instanceof Player && $entity instanceof Player) {
        // コード
    }
}
```