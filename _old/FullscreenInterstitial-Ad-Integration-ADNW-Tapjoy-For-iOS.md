# Tapjoyの実装
全画面インタースティシャル広告のメディエーション設定をするための、Tapjoyの実装手順を記載します。 スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[全画面インタースティシャル広告の実装](FullscreenInterstitial-For-iOS)

# Cocoapodsで導入する(推奨)

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```
pod 'TapjoySDK', '~> 12.0.0'

```

# 手動でライブラリを導入する

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

- FullscreenInterstitialAd-Adnw-SDKS.zipを解凍します。
- Tapjoy.embeddedframework フォルダーをドラッグアンドドロップでプロジェクトにコピーして追加してください。
- Tapjoy.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。

```
CFNetwork
CoreData
CoreMotion
ImageIO.framework (SDK 11.10 and higher)
libc++
libsqlite3.0
libz
MapKit
MediaPlayer
MobileCoreServices
PassKit (Can be marked Optional for compatibility with older version of  iOS)
Security
StoreKit (Can be marked Optional for compatibility with older versions iOS)
```


</details>


# Adapterの導入

- Tapjoy SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。

```
fullscreenMediation/Tapjoy/GNSAdapterTapjoyFullscreenInterstitialAd.h
fullscreenMediation/Tapjoy/GNSAdapterTapjoyFullscreenInterstitialAd.m
```