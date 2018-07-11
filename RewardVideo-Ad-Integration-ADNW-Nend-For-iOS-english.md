# Nend introduction

Describe the implementation procedure to mediate Nend with RewardVideo advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

# Cocoapods integration

* Currently Geniee Mediation SDK is working well with Nend SDK version 4.0.6

Add the following line to Podfile

```
pod 'NendSDK_iOS', '~> 4.0.6'
```

# Manual integration (deprecated)

If you install with Cocoapods, introduction by this procedure is unnecessary.

<details><summary>Click here to see manual integration</summary>

- Extract RewardVideoAd-Adnw-SDKS.zip
- Drag and drop the NendAd.embeddedframework folder to the project and add it.
- Add the path of the folder of NendAd.framework to Target > Build Settings > Framework Search Paths.
- Add the following necessary frameworks to Build Phases > Link Binary With Libraries.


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

# Nend Adapter

- Drag and drop the Nend SDK Adapter to the project and add it.

```
rewardMediation/Nend/GNSAdapterNendRewardVideoAd.h
rewardMediation/Nend/GNSAdapterNendRewardVideoAd.m
```


