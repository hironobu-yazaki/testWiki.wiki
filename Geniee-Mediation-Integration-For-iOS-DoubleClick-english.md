## iOS  Implementation of Geniee custom mediation about rewarded video ad of DoubleClick

Rewarded video ad is an advertisement format that displays video ads of approximate from 15 to 30 seconds and gives users items or points in the application.  
By using this feature, DoubleClick's Video Rewards will display video advertisements for each ad network with Geniee's mediation.

## Preparation for implementation

### Add GoogleMobileAds
Add the following to Podfile.

```
pod 'Google-Mobile-Ads-SDK'
```

### Add GNAdDFPRewardMediationAdapter
#### Introduce with Cocoapods
Add the following to Podfile.

```
pod 'Geniee-DFP-Mediation-Adapter'
```

#### Introduction with manual
<details><summary>About manual installation procedure
</summary>
Download GNAdDFPRewardMediationAdapter.

[GNAdDFPRewardMediationAdapter](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/develop/GNAdDFPRewardMediationAdapter/Framework)  

Copy GNAdDFPRewardMediationAdapter.framework to the project by drag-and-drop.

Select the project from the navigator area, then select "TARGET" -> "General".  
Add "GNAdDFPRewardMediationAdapter.framework" to "Embedded Binaries".
</details>

#### Common introduction contents
- Select "Pods/***.xconfig" from the navigator area.  
  Delete -framework "GoogleMobileAds" from "OTHER_LDFLAGS".
- Select a project from the navigator area, then select "TARGETS" -> "Build Settings".  
  Delete "GoogleMobileAds" from "Other Linker Flags".

### Add Geniee SDK
For installation of Geniee SDK, see the start guide.

[Start guide](Install-iOS-SDK-english.md)

### Add SDK and adapter for each ad network
For video rewarding, it is necessary to set SDK and adapter for each ad network.
Please refer to the introduction method from the link of the ad network from the following.

| Ad network | Version　|
|:---|---:|
| [maio](RewardVideo-Ad-Integration-ADNW-Maio-For-iOS-english.md) | 1.3.0 |
| [AppLovin](RewardVideo-Ad-Integration-ADNW-Applovin-For-iOS-english.md) | 5.0.1 | 
| [Unity Ads](RewardVideo-Ad-Integration-ADNW-UnityAds-For-iOS-english.md) | 2.2.1 | 
| [AdColony](RewardVideo-Ad-Integration-ADNW-AdColony-For-iOS-english.md) | 3.3.4 | 
| [Tapjoy](RewardVideo-Ad-Integration-ADNW-Tapjoy-For-iOS-english.md) | 11.12.2 | 
| [Vungle](RewardVideo-Ad-Integration-ADNW-Vungle-For-iOS-english.md) | 6.2.0 | 
| [Nend](RewardVideo-Ad-Integration-ADNW-Nend-For-iOS-english.md) | 4.0.6 | 
| [AMoAd](RewardVideo-Ad-Integration-ADNW-Amoad-For-iOS-english.md) | 5.2.1 | 

## 動画リワード広告の実装


### Delegate method implementation
Implement GADRewardBasedVideoAdDelegate.

- ObjectiveC
<details><summary>About Delegate implementation</summary>

Add import and Delegate to the header file.

例：ViewController.h
```
#import <GoogleMobileAds/GoogleMobileAds.h>
@interface ViewController <GADRewardBasedVideoAdDelegate>
```

Set Delegate

例：Viewcontroller.m

```
[GADRewardBasedVideoAd sharedInstance].delegate = self;
```

To receive notification from the SDK, implement the method of GADRewardBasedVideoAdDelegate.

例：Viewcontroller.m

```
// Tells the delegate that the reward based video ad has rewarded the user.
- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd didRewardUserWithReward:(GADAdReward *)reward {
}

// Tells the delegate that the reward based video ad failed to load.- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd didFailToLoadWithError:(NSError *)error {
}

// Tells the delegate that a reward based video ad was received.
- (void)rewardBasedVideoAdDidReceiveAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

// Tells the delegate that the reward based video ad opened.
- (void)rewardBasedVideoAdDidOpen:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

// Tells the delegate that the reward based video ad started playing.
- (void)rewardBasedVideoAdDidStartPlaying:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

// Tells the delegate that the reward based video ad completed playing.
- (void)rewardBasedVideoAdDidCompletePlaying:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

// Tells the delegate that the reward based video ad closed.
- (void)rewardBasedVideoAdDidClose:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}

// Tells the delegate that the reward based video ad will leave the application.
- (void)rewardBasedVideoAdWillLeaveApplication:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
}
```
</details>

- Swift
<details><summary>About Delegate implementation</summary>
Set Delegate.

```
GADRewardBasedVideoAd.sharedInstance().delegate = self
```

To receive notification from the SDK, implement the method of GADRewardBasedVideoAdDelegate.

```
extension ViewController : GADRewardBasedVideoAdDelegate {

    // Tells the delegate that the reward based video ad has rewarded the user.
    func rewardBasedVideoAd(_ rewardBasedVideoAd: GADRewardBasedVideoAd, didRewardUserWith reward: GADAdReward) {
    }
    
    // Tells the delegate that the reward based video ad failed to load.
    func rewardBasedVideoAd(_ rewardBasedVideoAd: GADRewardBasedVideoAd, didFailToLoadWithError error: Error) {
    }
    
    // Tells the delegate that a reward based video ad was received.
    func rewardBasedVideoAdDidReceive(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }
    
    // Tells the delegate that the reward based video ad opened.
    func rewardBasedVideoAdDidOpen(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }
    
    // Tells the delegate that the reward based video ad started playing.
    func rewardBasedVideoAdDidStartPlaying(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }
    
    // Tells the delegate that the reward based video ad completed playing.
    func rewardBasedVideoAdDidCompletePlaying(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }

    // Tells the delegate that the reward based video ad closed.
    func rewardBasedVideoAdDidClose(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }

    // Tells the delegate that the reward based video ad will leave the application.
    func rewardBasedVideoAdWillLeaveApplication(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
    }
}
```
</details>


### Load rewarded video ad

Set load request to UnitID and request video ad load.

Note:
  
If you want to display another video ad after a single video ad appears, you will need to run loadRequest again.

- ObjectiveC

```
DFPRequest *request = [DFPRequest request];
[[GADRewardBasedVideoAd sharedInstance] loadRequest:request withAdUnitID:@"YOUR_UNIT_ID"];
```

- Swift
```
let request :DFPRequest = DFPRequest()
GADRewardBasedVideoAd.sharedInstance().load(request, withAdUnitID: "YOUR_UNIT_ID")
```

### Display rewarded video

Make sure the video ad is ready and display the video ad.

- ObjectiveC

```
if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
    [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
}
```
- Swift

```
if GADRewardBasedVideoAd.sharedInstance().isReady == true {
    GADRewardBasedVideoAd.sharedInstance().present(fromRootViewController: self)
}
```
