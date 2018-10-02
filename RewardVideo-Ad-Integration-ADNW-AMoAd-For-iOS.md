# AMoAdの実装
動画リワード広告のメディエーション設定をするための、AMoAdの実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[動画リワード広告の実装](RewardVideo-For-iOS)


# 手動でライブラリを導入する

手動導入手順はこちら

- RewardVideoAd-Adnw-SDKS.zipを解凍します。
- AmoAdSdkフォルダーをドラッグアンドドロップでプロジェクトにコピーして追加してください。(added foldersをCreate groupsを選択)
- libAMoAd.aのフォルダのパスをTarget > Build Settings> Library Search Pathsに追加してください。
- 必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。
```
AdSupport.framework
AVFoundation.framework
CoreMedia.framework
SystemConfiguration.framework
StoreKit.framework
```

# Adapterの導入

- AMoAd SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- rewardMediation/Amoad/GNSAdapterAmoadRewardVideoAd.h
- rewardMediation/Amoad/GNSAdapterAmoadRewardVideoAd.m





