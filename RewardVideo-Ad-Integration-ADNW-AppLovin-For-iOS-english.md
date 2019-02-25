# AppLovin introduction

Describe the implementation procedure of AppLovin for mediation setting of video reward advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

## Cocoapods integration(Recommend)

* Currently Geniee Mediation SDK is working well with AppLovin SDK version 5.0.1

Add the following line to Podfile

```
pod 'AppLovinSDK','~> 5.1.1'
```
- `AppLovinSdkKey` to Info.plist  (If you want to check `AppLovinSdkKey `,please contact Geniee in charge)

![images/applovin_info_plist.png](images/applovin_info_plist.png)

## Manual integration

If you install with Cocoapods, introduction by this procedure is unnecessary.

<details><summary>Click here to see manual integration</summary>

Extract RewardVideoAd-Adnw-SDKS.zip

Drag and drop the applovin SDK folder to the project and add it.

Add the folder path of `libAppLovinSdk.a` to Target > Build Settings > Library Search Paths.

Drag and drop the Applovin SDK Adapter to the project and add it.

```
adapter/AppLovin/GNSAdapterAppLovinRewardVideoAd.h
adapter/AppLovin/GNSAdapterAppLovinRewardVideoAd.m
```

Add the following necessary frameworks to Build Phases > Link Binary With Libraries.

```
AdSupport.framework
AVFoundation.framework
CoreGraphics.framework
CoreMedia.framework
CoreTelephony.framework
StoreKit.framework (NEW)
SystemConfiguration.framework
UIKit.framework
WebKit.framework (OPTIONAL)
```


</details>

## Applovin Adapter

Drag and drop the Applovin SDK Adapter to the project and add it.

```
rewardMediation/AppLovin/GNSAdapterAppLovinRewardVideoAd.h
rewardMediation/AppLovin/GNSAdapterAppLovinRewardVideoAd.m
```




