# Maio introduction

Describe the implementation procedure to mediate Maio with RewardVideo advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

# Cocoapods integration

* Currently Geniee Mediation SDK is working well with Maio SDK version 1.3.0

Add the following line to Podfile

```
pod 'MaioSDK', '~> 1.3.0'
```

# Manual integration(deprecated)

If you install with Cocoapods, introduction by this procedure is unnecessary.

<!--<details><summary>Click here to see manual integration</summary>-->

- Extract RewardVideoAd-Adnw-SDKS.zip
- Drag and drop the Maio SDK framework to the project and add it.
- Add the path of `Maio.framework` folder to Target > Build Settings > Framework Search Paths

</details>

# Maio Adapter

- Drag and drop the Maio SDK Adapter to the project and add it.

```
rewardMediation/Maio/GNSAdapterMaioRewardVideoAd.h
rewardMediation/Maio/GNSAdapterMaioRewardVideoAd.m
```




