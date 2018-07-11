# AdColony introduction

Describe the AdColony implementation procedure for mediation setting of video reward advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

## Cocoapods integration

* Currently Geniee Mediation SDK is working well with AdColony SDK version 3.3.4

Add the following line to Podfile

```
pod 'AdColony', '~> 3.3.4'
```

## Manual integration (deprecated)

If you install with Cocoapods, introduction by this procedure is unnecessary.

<details><summary>Click here to see manual integration</summary>

Extract RewardVideoAd-Adnw-SDKS.zip

Drag and drop the AdColony SDK `AdColony.framework` to the project and add it.

Add the folder path of `AdColony.framework` to Target > Build Settings > Framework Search Paths.

Drag and drop the AdColony SDK Adapter to the project and add it.


```
adapter/AdColony/GNSAdapterAdColonyRewardVideoAd.h
adapter/AdColony/GNSAdapterAdColonyRewardVideoAd.m
```

Add the following necessary frameworks to Build Phases > Link Binary With Libraries.

```
libz.1.2.5.tbd
AdColony.framework
AdSupport.framework (Set to Optional)
AudioToolbox.framework
AVFoundation.framework
CoreGraphics.framework
CoreMedia.framework
CoreTelephony.framework
EventKit.framework
EventKitUI.framework
MediaPlayer.framework
MessageUI.framework
QuartzCore.framework
Social.framework (Set to Optional)
StoreKit.framework (Set to Optional)
SystemConfiguration.framework
WebKit.framework (Set to Optional)
```


</details>

## Adapter introduction

Drag and drop the AdColony SDK Adapter to the project and add it.

- rewardMediation/AdColony/GNSAdapterAdColonyRewardVideoAd.h
- rewardMeditation/AdColony/GNSAdapterAdColonyRewardVideoAd.m



