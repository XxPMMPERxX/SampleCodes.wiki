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

# フグのレンダーを変更する
<details>
<summary>サイズのVARIANT値</summary>

```php
const UNPUFFED = 0;
const SEMI_PUFFED = 1;
const FULLY_PUFFED = 2;
```
</details>

```php
$style = 0; // unpuffed
$entity->getNetworkProperties()->setInt(EntityMetadataProperties::VARIANT, $style);
```

# シュルカーの色を変更する
<details>
<summary>色のVARIANT値</summary>

```php
const COLOR_BLACK = 0;
const COLOR_RED = 1;
const COLOR_GREEN = 2;
const COLOR_BROWN = 3;
const COLOR_BLUE = 4;
const COLOR_PURPLE = 5;
const COLOR_CYAN = 6;
const COLOR_LIGHT_GRAY = 7;
const COLOR_GRAY = 8;
const COLOR_PINK = 9;
const COLOR_LIME = 10;
const COLOR_YELLOW = 11;
const COLOR_LIGHT_BLUE = 12;
const COLOR_MAGENTA = 13;
const COLOR_ORANGE = 14;
const COLOR_WHITE = 15;
const COLOR_DEFAULT = 16;
```
</details>

```php
$color = 16; // default
$entity->getNetworkProperties()->setInt(EntityMetadataProperties::VARIANT, $color);
```