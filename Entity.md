# 基礎知識
```php
// TODO
```

# IronGolemのひび割れ具合を調整する
```php
/** @var IronGolem&Living $ironGolem */
/** @var int $health */

$ironGolem->getAttributeMap()->get(Attribute::HEALTH)->setValue($health);
foreach ($ironGolem->getViewers() as $viewer) {
    if (!$viewer->isConnected()) continue;
    $viewer->getNetworkSession()->getEntityEventBroadcaster()->syncAttributes(
        [$viewer->getNetworkSession()],
        $ironGolem,
        $ironGolem->getAttributeMap()->getAll()
    );
}
```