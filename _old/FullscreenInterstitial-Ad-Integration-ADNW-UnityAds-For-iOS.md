# UnityAdsの実装
全画面インタースティシャル広告のメディエーション設定をするための、UnityAdsの実装手順を記載します。 スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[全画面インタースティシャル広告の実装](FullscreenInterstitial-For-iOS)

# Cocoapodsで導入する(推奨)

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```
pod 'UnityAds', '~> 2.3.0'

```

# 手動でライブラリを導入する

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

- FullscreenInterstitialAd-Adnw-SDKS.zipを解凍します。
- Unity Ads SDK framework をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- UnityAds.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

</details>


# Adapterの導入

- UnityAds SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。

```
fullscreenMediation/UnityAds/GNSAdapterUnityAdsFullscreenInterstitialAd.h
fullscreenMediation/UnityAds/GNSAdapterUnityAdsFullscreenInterstitialAd.m
```