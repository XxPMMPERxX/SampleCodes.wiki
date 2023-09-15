# ExtraData
```php
$extraData = $player->getPlayerInfo()->getExtraData();

$extraData["AnimatedImageData"]; // ?
$extraData["ArmSize"]; // wide or slim ...?
$extraData["CapeData"]; // マントのスキンのByteデータ値
$extraData["CapeId"]; // マントのID
$extraData["CapeImageHeight"]; // マントの縦幅
$extraData["CapeImageWidth"]; // マントの横幅
$extraData["CapeOnClassicSkin"]; // ?
$extraData["ClientRandomId"]; // ランダムなID
$extraData["CompatibleWithClientSideChunkGen"]; // 0 or 1 ? 
$extraData["CurrentInputMode"]; // 現在の操作タイプ*
$extraData["DefaultInputMode"]; // デフォルトの操作タイプ*
$extraData["DeviceId"]; // デバイスのID
$extraData["DeviceModel"]; // デバイスのモデル
$extraData["DeviceOS"]; // デバイスのOS*
$extraData["GameVersion"]; // ゲームのバージョン
$extraData["GuiScale"]; // Guiのスケール
$extraData["IsEditorMode"]; // エディターモードか否か
$extraData["LanguageCode"]; // ゲームの設定言語
$extraData["OverrideSkin"]; // ?
$extraData["PersonaPieces"]; // ?
$extraData["PersonaSkin"]; // ?
$extraData["PieceTintColors"]; // ?
$extraData["PlatformOfflineId"]; // ?
$extraData["PlatformOnlineId"]; // ?
$extraData["PlatformUserId"]; // ?
$extraData["PlayFabId"]; // ?
$extraData["PremiumSkin"]; // ?
$extraData["SelfSignedId"]; // ?
$extraData["ServerAddress"]; // アドレス
$extraData["SkinAnimationData"]; // ?
$extraData["SkinColor"]; // ?
$extraData["SkinData"]; // スキンのByte値データ
$extraData["SkinGeometryData"]; // スキンのジオメトリデータ
$extraData["SkinGeometryDataEngineVersion"]; // スキンのジオメトリデータのバージョン
$extraData["SkinId"]; // スキンのID (おそらく"<スキンパックのUUID>.<スキンの名前>")
$extraData["SkinImageHeight"]; // スキンの縦幅
$extraData["SkinImageWidth"]; // スキンの横幅
$extraData["SkinResourcePatch"]; // ?
$extraData["ThirdPartyName"]; // ゲーマータグ
$extraData["ThirdPartyNameOnly"]; // ?
$extraData["TrustedSkin"]; // ?
$extraData["UIProfile"]; // Classic or Pocket*
```
[InputMode](https://github.com/pmmp/BedrockProtocol/blob/master/src/types/InputMode.php)  
[DeviceOS](https://github.com/pmmp/BedrockProtocol/blob/master/src/types/DeviceOS.php)  
[UIProfile](https://github.com/pmmp/BedrockProtocol/blob/master/src/types/UIProfile.php)
