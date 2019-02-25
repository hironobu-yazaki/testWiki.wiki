## SDKバージョンの確認

広告が表示されない等の問題が発生した場合、SDKのバージョンをご確認ください。

## 最新バージョンのリンク
現在の最新バージョンは以下のURLからご確認ください。<br>
[https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master#latest-sdk-version](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master#latest-sdk-version)


## バージョンの確認方法
### Frameworkの確認方法
Frameworkのライブラリを確認する場合は、Finderの右クリックメニューから`情報を見る`を選択し、`バージョン`を確認してください。
![image](images/confirm-sdk-version.png)

### rewardMediation Adapterの確認方法
rewardMediation Adapterのバージョンを確認する場合は、Adapterのソースコードの`adapterVersion`メソッドに記載されている数値を確認してください。
![image](images/confirm-adapter-version.png)


## DFP Adapterのバージョンルール
GNAdSDK:3.3.0よりDFP Adapterのバージョンルールは`<GNAdSDK SDK version>.<adapter patch version>`となります。そのため、GNAdSDKのバージョンが上がる場合はそのSDKで動作検証が完了したDFP Adapterが作成されます。また、DFP Adapterの修正がある場合はadapter patch versionが上がります。<br>
例えばGNAdSDK:3.3.0であれば、GNAdDFPBannerMediationAdapterのバージョンは3.3.0.0となりますが、DFP Adapterの修正がある場合は3.3.0.1となります。

