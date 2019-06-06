# Getting started

This guide explains how to install Geniee Ad SDK on your application

## Cocoapods integration

Add the following line to Podfile

```
pod 'Geniee-iOS-SDK', :git => 'https://github.com/geniee-ssp/Geniee-iOS-SDK.git', :branch => 'master'
```

## Manual integration(deprecated)

<details><summary>Click here to see manual integration</summary>
### Download Geniee SDK

Download Geniee iOS SDK from the following URL.


- **[Geniee-iOS-SDK](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/GNAdSDK/Framework)**

### Xcode configuration

1. Uncompress Geniee iOS SDK
2. Add `GNAdSDK.framework`

Right-click the project icon in Xcode's Project Explorer and add `GNAdSDK.framework` from `[Add Files to ..]`

「Build Settings」→「Framework Search Paths」(Set the path of `GNAdSDK.framework`)
![image](images/add-sdk.png)

3. Add additional neccesary frameworks  

1. Open the project settings
2. Select Build Phases
3. Expand Link Binary With Libraries
4. Add the following frameworks.

- `UIkit.framework`
- `AdSupport.framework`
- `CoreGraphics.framework`
- `CoreLocation.framework`
- `CoreTelephony.framework`
- `libxml.2.2.tbd`
- `SystemConfiguration.framework`
- `AVFoundation.framework`
- `AudioToolbox.framework`
- `CoreFoundation.framework`
- `CoreMedia.framework`
- `QuartzCore.framework`
- `MessageUI.framework`
- `Foundation.framework`

4. Add `Reachability` library for internet connection
- If `Reachability ` is NOT added, then add `Reachability.h` and `Reachability.m` to your project. Otherwise, it is unncessary to add again because errors might occur

5. Add `KissXML` library
1. If `KissXML` is NOT added, then add `KissXML.m` and `KissXML.h` to your project. Otherwise, it is unncessary to add again because errors might occur
2. Add `-lxml2` to `Other Linker Flags` in the project's `Build Settings`.
3. Add `${SDKROOT}/usr/include/libxml2` to `Header Search Paths` of the project's `Build Settings`.

6. The SDK uses ARC（Automatic Reference Countint)
1. When adding SDK to a project not using ARC, set the option to enable ARC appropriately.
2. For setting, select the target in the project route and add `-fobjc-arc` to `Build Settings` → `Linking` → `Other Linker Flags`.

7. Disable Bitcode
1. When using advertisement SDK of version less than V.2.1.3, change the project's `Enable Bitcode` to invalid in Xcode 7.
2. To change, select the target in the project route and set `No` to `Build Settings` → `Build Options` → `Enable Bitcode`

</details>
