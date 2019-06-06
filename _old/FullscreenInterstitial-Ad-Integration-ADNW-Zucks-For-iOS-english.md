# Zucks introduction

Describe the implementation procedure to mediate Zucks with FullscreenInterstitial advertisement. For implementation of the startup guide and fullscreen interstitial advertisement, refer to the following implementation procedure.

[Startup](Install-iOS-SDK-english.md)<br>
[Implementation of fullscreen interstitial advertisement](FullscreenInterstitial-For-iOS-english.md)

# Cocoapods integration(recommended)

* Currently Geniee Mediation SDK is working well with Zucks SDK version 1.3.0

Add the following line to Podfile

```
pod 'ZucksAdNetworkSDK'
```

# Manual integration

If you install with Cocoapods, introduction by this procedure is unnecessary.

<!--<details><summary>Click here to see manual integration</summary>-->

- Extract FullscreenInterstitialAd-Adnw-SDKS.zip
- Drag and drop the ZucksAdNetworkSDK.framework to the project and add it.
- Add the path of `ZucksAdNetworkSDK.framework` folder to Target > Build Settings > Framework Search Paths

</details>

# Zucks Adapter

- Drag and drop the Zucks SDK Adapter to the project and add it.

```
fullscreenMediation/Zucks/GNSAdapterZucksFullscreenInterstitialAd.h
fullscreenMediation/Zucks/GNSAdapterZucksFullscreenInterstitialAd.m
```




