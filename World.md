# 基礎知識
```php
// TODO
```

# サウンドの再生
## WorldのaddSound関数
```php
$sound = new XXXSound();
$world->addSound($sound);
```

## PlaySoundPacket
```php
$pk = new PlaySoundPacket();
$pk->soundName = "<sound name>"; // string
$pk->volume = 1.0; // float
$pk->pitch = 1.0; // float
$player->getNetworkSession()->sendDataPacket($pk);
```
[サウンド名一覧](https://gist.github.com/Nnse/db6561e32f19547bc33f8a81b44d063b)

## LevelSoundEventPacket
```php
$result = new LevelSoundEventPacket();
$result->sound = $sound;
$result->position = $position;
$result->extraData = -1;
$player->getNetworkSession()->sendDataPacket($pk);
```

# パーティクルの生成
## WorldのaddParticle関数
```php
$particle = new XXXParticle();
$world->addParticle($particle);
```

## SpawnParticleEffectPacket
```php
$pk = SpawnParticleEffectPacket::create(
    DimensionIds::OVERWORLD,
    -1,
    $position,
    $particleName,
    null
);
$player->getNetworkSession()->senddataPacket($pk);
```

## LevelEventPacket
```php
$pk = LevelEventPacket::create($event, 0, $position);
$player->getNetworkSession()->senddataPacket($pk);
```