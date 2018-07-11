# Tapjoy introduction

Describe the AdColony implementation procedure for mediation setting of video reward advertisement. For implementation of the startup guide and video reward advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of video reward advertisement](RewardVideo-For-iOS-english.md)

# Cocoapods integration

* Currently Geniee Mediation SDK is working well with Tapjoy SDK version 11.12.2

Add the following line to Podfile

```
pod 'TapjoySDK', '~> 11.12.2'
```

# Manual integration (deprecated)

If you install with Cocoapods, introduction by this procedure is unnecessary.

<details><summary>Click here to see manual integration</summary>

- Extract RewardVideoAd-Adnw-SDKS.zip
- Drag and drop the `Tapjoy.embeddedframework` folder to the project and add it.
- Add the path of the folder of Tapjoy.framework to Target > Build Settings > Framework Search Paths.

Add the following necessary frameworks to Build Phases > Link Binary With Libraries.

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

# Tapjoy Adapter

- Drag and drop the Tapjoy SDK Adapter to the project and add it.

```
rewardMediation/Tapjoy/GNSAdapterTapjoyRewardVideoAd.h
rewardMediation/Tapjoy/GNSAdapterTapjoyRewardVideoAd.m
```
