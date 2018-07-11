# AppLovinの実装
動画リワード広告のメディエーション設定をするための、AppLovinの実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[動画リワード広告の実装](RewardVideo-For-iOS)

# Cocoapodsで導入する

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```
pod 'AppLovinSDK','~> 5.0.1'

```
- AppLovin SDK key を Info.plist に追加してください。(Geniee担当にご連絡お願いします

# 手動でライブラリを導入する(非推奨)

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

RewardVideoAd-Adnw-SDKS.zipを解凍します。
applovin SDK フォルダをドラッグアンドドロップでプロジェクトにコピーして追加してください。

libAppLovinSdk.aのフォルダのパスをTarget > Build Settings> Library Search Pathsに追加してください。

applovin SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。

adapter/AppLovin/GNSAdapterAppLovinRewardVideoAd.h
adapter/AppLovin/GNSAdapterAppLovinRewardVideoAd.m

必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。
- AdSupport.framework
- AVFoundation.framework
- CoreGraphics.framework
- CoreMedia.framework
- CoreTelephony.framework
- StoreKit.framework (NEW)
- SystemConfiguration.framework
- UIKit.framework
- WebKit.framework (OPTIONAL)


</details>

# Adapterの導入

- AppLovin SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- rewardMediation/AppLovin/GNSAdapterAppLovinRewardVideoAd.h
- rewardMediation/AppLovin/GNSAdapterAppLovinRewardVideoAd.m




