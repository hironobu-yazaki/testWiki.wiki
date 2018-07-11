# AdColonyの実装
動画リワード広告のメディエーション設定をするための、AdColonyの実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[動画リワード広告の実装](RewardVideo-For-iOS)

# Cocoapodsで導入する

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが3.3.4になります。

```

pod 'AdColony', '~> 3.3.4'
```

# 手動でライブラリを導入する(非推奨)

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

RewardVideoAd-Adnw-SDKS.zipを解凍します。

AdColony SDK framework をドラッグアンドドロップでプロジェクトにコピーして追加してください。

AdColony.framework

AdColony.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

AdColony SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。

adapter/AdColony/GNSAdapterAdColonyRewardVideoAd.h

adapter/AdColony/GNSAdapterAdColonyRewardVideoAd.m

必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。
```
libz.1.2.5.tbd
AdColony.framework
AdSupport.framework (Set to Optional)
AudioToolbox.framework
AVFoundation.framework
CoreGraphics.framework
CoreMedia.framework
CoreTelephony.framework
EventKit.framework
EventKitUI.framework
MediaPlayer.framework
MessageUI.framework
QuartzCore.framework
Social.framework (Set to Optional)
StoreKit.framework (Set to Optional)
SystemConfiguration.framework
WebKit.framework (Set to Optional)
```


</details>

# Adapterの導入

AdColony SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。  

- rewardMediation/AdColony/GNSAdapterAdColonyRewardVideoAd.h
- rewardMeditation/AdColony/GNSAdapterAdColonyRewardVideoAd.m



