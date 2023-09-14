# ドアやゲートの開け閉め
```php
if ($block instanceof Door) {
    $open = true;
    $block->setOpen($open);
}

if ($block instanceof Trapdoor) {
    $open = true;
    $block->setOpen($open);
}

if ($block instanceof FenceGate) {
    $open = true;
    $block->setOpen($open);
}
```

# チェストの中身を取得
```php
$chest = $world->getTile($block->getPosition());
if ($chest instanceof TileChest) {
    $contents = $chest->getInventory()->getContents();
}
```

# 釜戸の中身を取得
```php
$furnace = $world->getTile($block->getPosition());
if ($furnace instanceof TileFurnace) {
    $result = $furnace->getInventory()->getItem(FurnaceInventory::SLOT_RESULT);
    $fuel = $furnace->getInventory()->getItem(FurnaceInventory::SLOT_FUEL);
    $input = $furnace->getInventory()->getItem(FurnaceInventory::SLOT_INPUT);
}
```

# 看板の文字取得
```php
if ($block instanceof BaseSign) {
    $signText = $block->getText();
    $line1 = $signText->getLine(0); // string
    $line2 = $signText->getLine(1);
    $line3 = $signText->getLine(2);
    $line4 = $signText->getLine(3);

    $lines = $signText->getLines(); // string[]
}
```