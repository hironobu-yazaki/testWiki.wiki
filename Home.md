# Firebase & AdMob/AdManager の実装方法について


## 概要
FirebaseのRemoteConfigの実装方法とGoogle AdMob/AdManagerを使用しての広告表示の実装方法の資料です。  
- FirebaseのRemoteConfig機能で広告表示に使用する広告IDの取得します。  
- 上記で取得したIDを使用して、Google AdMob/AdManagerで実際の広告の取得/表示を行います。


## 実装手順
### 1. アプリのプロジェクト設定
#### 1.1. Firebase初期設定
1. Firebase管理画面よりプロジェクトを作成し、アプリの登録を行います。

2. アプリを登録する際、Firebaseへアクセスするための情報が記載されたファイル`GoogleService-Info.plist`をダウンロードする手順があるのでダウンロードします。(または、登録したアプリの設定画面よりファイルをダウンロードできます。)

3. ダウンロードしたファイル`GoogleService-Info.plist`を、アプリのプロジェクトへ追加します。  

	Firebase初期設定については以下のURLを参考にしてください。
	[FirebaseをiOSプロジェクトに追加する](https://firebase.google.com/docs/ios/setup?hl=ja)

#### 1.2. RemoteConfig初期設定
1. plistファイルを作成し、defaultのID(広告ID)について記載します。これはFirebaseのRemoteConfig機能から広告IDを取得できない場合に使用されます。

	| Key | Type | Value |
	| :-- | :-- | :--|
	| Firebaseキー(FirebaseプロジェクトのRemoteConfig機能から確認できます) | String | 広告ID(AdMob or AdManagerの管理画面から確認できます) |

	Firebase RemoteConfigの初期設定については以下のURLを参考にしてください。  
	[アプリ内デフォルト パラメータ値を設定する](https://firebase.google.com/docs/remote-config/use-config-ios)

#### 1.3. Frameworkの取り込み
1. Podfileに以下の記述を追加してください。(Podfileがない場合はコマンド`pod init`で作成します)

	```
	# GoogleAdSDK
	pod 'Google-Mobile-Ads-SDK'
	# Firebase
	pod 'Firebase/Core'
	pod 'Firebase/RemoteConfig'
	```

2. コマンド`pod install`でFrameworkをプロジェクトへ取り入れます。

#### 1.4. Google AdMob/AdManager初期設定
1. 広告表示に使用する機能を選択します。  
	ファイル`Info.plist`に以下のどちらかの内容を記載します。  
	指定しない場合、起動時アプリがクラッシュします。  

	| 機能 | Key | Type | Value |
	| :-- | :-- | :-- | :-- |
	| Google AdMobを使用する場合 | GADApplicationIdentifier | String | アプリID(AdMobの管理画面から確認できます) |
	| Google AdManagerを使用する場合 | GADIsAdManagerApp | Bool | YES |

### 2. アプリの処理実装
#### 2.1. 初期化処理
アプリケーション起動後処理(AppDelegate)にGoogleMobileAdの初期化処理とFirebaseの初期化処理を追加します。

```swift
import Firebase
import GoogleMobileAds

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.

        // Initialize GoogleMobileAd.
        GADMobileAds.sharedInstance().start(completionHandler: nil)
        // Initialize Firebase.
        FirebaseApp.configure()

        return true
    }
}
```

#### 2.2. Firebase処理
詳細なFirebaseのRemoteConfig機能については以下のURLを参考してください。

参考サイト：[Firebase Remote ConfigをiOSで使用する](https://firebase.google.com/docs/remote-config/use-config-ios?hl=ja)

##### 2.2.1 初期処理
1. Firebase機能を使用するため、import処理を追加します。

	```swift
	import Firebase
	```

2. メソッド`viewDidLoad`で、以下の初期処理を行います。
	- RemoteConfigオブジェクトの取得。  
	- (option処理、debug用です) アプリのデベロッパーが本番環境のアプリで許可されているよりも高い頻度でアプリデータを更新したい場合は”RemoteConfigSettings(developerModeEnabled: true)”の設定を行います。  
	- RemoteConfig機能で情報が取得できなかった場合のdefault値指定(`remoteConfig.setDefaults`処理で、plistファイル(`1.2.`で作成)を指定します)  
	- 

	```swift
	// FirebaseのRemoteConfig機能をDeveloperModeで動作させるか
	// FIREBASE_DEVELOPER_MODE: Bool
	
	// 1.2.で作成したplistファイル名
	// FIREBASE_DEFAULT_REMOTE_CONFIG: String
	
	// AdId.
	var unitId: String! = nil
	// Firebase.
	var remoteConfig: RemoteConfig! = nil
	
	override func viewDidLoad() {
	    remoteConfig = RemoteConfig.remoteConfig()
	    if (FIREBASE_DEVELOPER_MODE) {
	        remoteConfig.configSettings = RemoteConfigSettings(developerModeEnabled: true)
	    }
	    remoteConfig.setDefaults(fromPlist: FIREBASE_DEFAULT_REMOTE_CONFIG)
	}
	```

##### 2.2.2 広告ID取得処理
1. `remoteConfig.fetch`処理でFirebaseへ広告IDのフェッチ要求を行います。  
	初期処理でdefault値登録を行った場合は、取得に失敗した場合でも登録したdefault値が返却されるので、エラーチェックは特に必要ありません。

	```swift
	// キャッシュ有効期間
	// FIREBASE_FETCH_TIME_INTERVAL: Double
	
	// Firebaseキー(FirebaseのRemoteConfig機能の管理画面から確認できる)
	// KEY_REMOTE_CONFIG: String
	
	remoteConfig.fetch(withExpirationDuration: 	TimeInterval(FIREBASE_FETCH_TIME_INTERVAL)) { (status, error) -> Void in
	    if (status == .success) {
	        self.remoteConfig.activateFetched()
	    }
	    self.unitId = self.remoteConfig[KEY_REMOTE_CONFIG].stringValue
	}
	```

#### 2.3. 広告表示処理(AdMob/AdManager)
以下のサイトを参考に実装してください。

| AdMob | AdManager | 備考 |
| :-- | :-- | :-- |
| [初期処理](https://developers.google.com/admob/ios/quick-start?hl=ja) | [初期処理](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start) | 上記手順で実装済みです。 |
| [バナー広告](https://developers.google.com/admob/ios/banner?hl=ja) | [バナー広告](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/quick-start) | 左記サイトを参考に実装してください。 |
| [インターステシャル広告](https://developers.google.com/admob/ios/interstitial?hl=ja) | [インターステシャル広告](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/interstitial) | 左記サイトを参考に実装してください。 |
| [リワード広告](https://developers.google.com/admob/ios/rewarded-video?hl=ja) | [リワード広告](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-video) | 左記サイトを参考に実装してください。 |
| [リワード広告(New APIs)](https://developers.google.com/admob/ios/rewarded-ads?hl=ja) | [リワード広告(New APIs)](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/rewarded-ads) | 左記サイトを参考に実装してください。 |


