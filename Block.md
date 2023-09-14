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