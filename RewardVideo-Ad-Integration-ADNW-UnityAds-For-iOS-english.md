# UnityAds introduction

Describe the UnityAds implementation procedure for mediation setting of video reward advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

# Cocoapods integration

* Currently Geniee Mediation SDK is working well with Tapjoy SDK version 2.2.1

Add the following line to Podfile


```
pod 'UnityAds', '~> 2.2.1'
```

# Manual integration (deprecated)

If you install with Cocoapods, introduction by this procedure is unnecessary.

<details><summary>Click here to see manual integration</summary>

- Extract RewardVideoAd-Adnw-SDKS.zip
- Drag and drop the Ads SDK framework folder to the project and add it.
- Add the path of the folder of UnityAds.framework to Target > Build Settings > Framework Search Paths.


</details>

# Unity Adapter

- Drag and drop the Unity Ads SDK Adapter to the project and add it.

```
rewardMediation/UnityAds/GNSAdapterUnityAdsRewardVideoAd.h
rewardMediation/UnityAds/GNSAdapterUnityAdsRewardVideoAd.m
```


