# CARewardの実装
動画リワード広告のメディエーション設定をするための、CARewardの実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[動画リワード広告の実装](RewardVideo-For-iOS)


# 手動でライブラリを導入する

手動導入手順はこちら
- RewardVideoAd-Adnw-SDKS.zipを解凍します。
- MediaSDK.framework をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- MediaSDK_Resources.bundleをドラッグアンドドロップでプロジェクトにコピーして追加してください。
- MediaSDK_Resources.bundle
- MediaSDK.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。

```
AdSupport.framework (Optional)
WebKit.framework (Optional)
StoreKit.framework (Optional)
AVFoundation.framework
CoreMedia.framework
```

# Adapterの導入

- CAReward SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- rewardMediation/CAReward/GNSAdapterCARewardRewardVideoAd.h
- rewardMediation/CAReward/GNSAdapterCARewardRewardVideoAd.m




