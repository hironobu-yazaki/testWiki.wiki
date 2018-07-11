# Maioの実装
動画リワード広告のメディエーション設定をするための、Maioの実装手順を記載します。 スタートアップガイドや動画リワード広告の実装については、以下の実装手順を参照して下さい。

[スタートアップ](Install-iOS-SDK)<br>
[動画リワード広告の実装](RewardVideo-For-iOS)

# Cocoapodsで導入する

Podfileに以下を記述します。
* GenieeSDKメディエーションとして確認できているバージョンが1.3.0になります。

```

pod 'MaioSDK', '~> 1.3.0'

```

# 手動でライブラリを導入する(非推奨)

Cocoapodsで導入していただいた場合、この手順での導入は不要です。

<details><summary>手動導入手順はこちら</summary>

- RewardVideoAd-Adnw-SDKS.zipを解凍します。
- Maio SDK framework をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- Maio.frameworkのフォルダのパスをTarget > Build Settings> Framework Search Pathsに追加してください。

</details>

# Adapterの導入

- Maio SDK Adapter をドラッグアンドドロップでプロジェクトにコピーして追加してください。
- rewardMediation/Maio/GNSAdapterMaioRewardVideoAd.h
- rewardMediation/Maio/GNSAdapterMaioRewardVideoAd.m




