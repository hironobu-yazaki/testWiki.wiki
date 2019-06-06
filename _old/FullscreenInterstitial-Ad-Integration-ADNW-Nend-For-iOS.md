# Nendの実装
全画面インタースティシャル広告のメディエーション設定をするための、Nendの実装手順を記載します。 スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[全画面インタースティシャル広告の実装](FullscreenInterstitial-For-iOS)

# Cocoapodsで導入する(推奨)

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```

pod 'NendSDK_iOS', '~> 5.0.2'

```

# 手動でライブラリを導入する

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

- FullscreenInterstitialAd-Adnw-SDKS.zipを解凍します。
- NendAd.embeddedframework フォルダーをドラッグアンドドロップでプロジェクトにコピーして追加してください。
- NendAd.embeddedframework フォルダー
- NendAd.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

- 必要なフレームワークを Build Phases > Link Binary With Libraries に追加してください。
```
AdSupport.framework
Security.framework
ImageIO.framework
AVFoundation.framework
CoreMedia.framework
SystemConfiguration.framework
WebKit.framework 
CoreLocation.framework
CoreMotion.framework
CoreTelephony.framework
```
</details>

# Adapterの導入

- Nend SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- fullscreenMediation/Nend/GNSAdapterNendFullscreenInterstitialAd.h
- fullscreenMediation/Nend/GNSAdapterNendFullscreenInterstitialAd.m


