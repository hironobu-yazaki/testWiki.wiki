# AppLovinの実装
全画面インタースティシャル広告のメディエーション設定をするための、AppLovinの実装手順を記載します。 スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[全画面インタースティシャル広告の実装](FullscreenInterstitial-For-iOS)

# Cocoapodsで導入する(推奨)

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```
pod 'AppLovinSDK','~> 5.0.1'

```
- `AppLovinSdkKey` を Info.plist に追加してください。(Applovin KeyについてはGeniee担当にご連絡お願いします

![images/applovin_info_plist.png](images/applovin_info_plist.png)

# 手動でライブラリを導入する

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

FullscreenInterstitialAd-Adnw-SDKS.zipを解凍します。
applovin SDK フォルダをドラッグアンドドロップでプロジェクトにコピーして追加してください。

libAppLovinSdk.aのフォルダのパスをTarget > Build Settings> Library Search Pathsに追加してください。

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
- fullscreenMediation/AppLovin/GNSAdapterAppLovinFullscreenInterstitialAd.h
- fullscreenMediation/AppLovin/GNSAdapterAppLovinFullscreenInterstitialAd.m




