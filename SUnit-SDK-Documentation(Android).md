## 1 Overview

This document describes the service content of the SUnit Aggregation SDK and the technical integration method.

The SUnit SDK is a package of commercial solutions provided by SHAREit to game partners, including an advertising module, a data acquisition module, a login module, and an online payment service module. It can be used by game partners to integrate into their own applications according to their needs.

-	**Advertising**
  Get access to nine mainstream online advertising platforms including AdColony, Admob, AppLovin, Facebook, UnityAd, Vungle, Mopub, Ironsource Fyber with  interstitial and rewarded video Ad available. 
-	**Data collection**
  Provides the ability to collect user behavior data, which can be used by merchants to customize the collection and reporting of events and provide services for data refinement operations.  
-	**Login**
  Get access to a set of light and compact login feature
-	**Online payment**
   Online payment is available among India, Indonesia, the Philippines, and other countries. Payment methods include e-wallets, debit cards, credit cards, online banking, telephone payment, and offline outlets. 

## 2 Preparation
### 2.1 Get the necessary setup info

Our game parnters are able to get the key info below from  SHAREit AM

| Module                    | ID info for configuration                                    |
| :------------------------ | :----------------------------------------------------------- |
| AD                        | [Required]  AppID, UnitID (depending on the selected ad platform) <br/>[Optional] ADMOB_APP_ID (if needed) <br/>[Optional] APPLOVIN_SDK_KEY (If needed) |
| Game                      | [Required] gameSecret（secret key for login）                                         |
| Payment                   | [Required] Payment merchant number, payment key              |
| Data reporting            | [Required] FLURRY_API_KEY                                    |
| Embedded Ad Configuration | [Required] default_layer file                                |

> AppID is still required if the ad is not used

### 2.2 Get SDK Package

SUnit SDK package will be provided by SHAREit, the latest verison is 1.2.0
```
// @See shareit_sdk.gradle
implementation "com.sunit:aggregation-android:VERSION_SUNIT"
```
## 3 SDK calling method
### 3.1 SdkVersion Intro
•	minSdkVersion 16 or later<br/>
•	compileSdkVersion 26 or later

### 3.2 Import SDK

**1. Add shareit_sdk.gradle into the root directory of the main module and introduce dependencies in build.gradle: the wrapped code between SHAREit start and SHAREit end**

```
 // must be applied after your artifact generating plugin (eg. java / com.android.library/ com.android.application)
   apply from: "shareit_sdk.gradle"

```

**4. Copy the default_layer file obtained in 2.1 to assets file**

### 3.3 Configure AndroidManifest.xml

Replace the "Ad AppId" in 2.1 with "YOUR_APP_ID" in the example below

```
<manifest>
    <application>
         <meta-data android:name="com.ushareit.ads.KEY_APP_ID"
             android:value="YOUR_APP_ID"/>
    </application>
</manifest> 
```

> ***YOUR_APP_ID is a necessary parameter. If it is not configured, the Crash prompt will be thrown in test mode; initialization will fail and ads cannot be obtained***

### 3.4 SDK Initialization
Steps to configure  Initialization are as followes:

```
<!-- App channel -->
<meta-data
android:name="com.sunit.channel"
android:value="SHAREit" />

<!--  'debug' is equal to test mode -->
<meta-data
android:name="com.sunit.mode"
android:value="debug" />

<!--  If the application has only one Activity , there is no need to add the string below . If there are multiple activities , the main Activity path will be added into the value part -->
<meta-data
android:name="com.sunit.mainActivity"
android:value="com.unityplayer.UnityActivity" />

<!-- If the application has only one Progress , there is no need to add the string below. If there are multiple processes in the Application, you need to declare the name of the ad-supported processes-->
<meta-data
android:name="com.sunit.adProcess"
android:value="processName" />
```

### 3.5 Proguard configuration

Provide proguard configuration by consumer-proguard-files, no need to modify the obfuscated file.

> ***If the Aggregation SDK is introduced in the Library Module, please avoid the module's secondary confusion on the SDK.***

### 3.6 Ad network SDK dependencies

-	**Admob integration**
  Steps to configure the meta-data in the Manifest file are shown below if you need to integrate Admob.   

```
<meta-data
 android:name="com.google.android.gms.ads.APPLICATION_ID"
 android:value="ADMOB_APP_ID" />
```

>***ADMOBAPPID will be provided by the SHAREit ***

### 3.7 Flurry data collection dependencies

Steps to configure the meta-data in the Manifest file are shown below if you need to integrate Flurry.  

```
<meta-data
  android:name="flurry.sdk.API_KEY"
  android:value="FLURRY_API_KEY" />  
```

>***FLURRY_API_KEY provided by the SHAREit service docker***

### 3.8 SD card STORAGE permission
1. We strongly recommend to add WRITE_EXTERNAL_STORAGE permission, and it must be copied as follows. (This permission is conducive to increasing advertising revenue!!!)

```
<uses-permission      
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28"
    tools:replace="android:maxSdkVersion"/>
```


2. The way to apply the permission mentioned above is as follows:

```
   if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_EXTERNAL_STORAGE)
           != PackageManager.PERMISSION_GRANTED || ContextCompat.checkSelfPermission(this,
                Manifest.permission.WRITE_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED) {
       // Permission is not granted
       ActivityCompat.requestPermissions(this,
               new String[]{Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE},
               0);
   }
```

## 4 Interface Parameter Intro

### 4.1 Data reporting

#### 4.1.1 Data reporting interface for “Game Level Start” 

The game level is reported at the beginning, level indicates the current level.

```
SHAREitAggregation.gameLevelStart(String level);
```

After the player dies, the level restarts and the level start event is reported again.
If the game does not have a level concept, similar to a game or a game, the event must be reported at the beginning of the game.
At this time, the parameter level uses -1, such as:

```
SHAREitAggregation.gameLevelStart(“-1”);
```

#### 4.1.2 Data reporting interface for “Game level end” 

Reported at the end of the game level, level indicates the current level.

```
SHAREitAggregation.gameLevelEnd(String level);
```

If the player actively exits the game by pressing the return key during the game or the player dies, it is also considered as the end of the level and a level end event needs to be reported.
If the game does not have a level concept, similar to a game or a game, this event should also be reported when the game ends.
Parameter level uses -1, such as:

```
SHAREitAggregation.gameLevelEnd(“-1”);
```

#### 4.1.3 Common data reporting interface for "onEvent" (no need to pay attention to this method if no event is reported)

The general data reporting is reported through the interface onEvent. The interface specific parameters are as follows

```
void onEvent(final Context context, final String eventId, final HashMap<String, String> params) 
// Parameter description:
context : Context object
eventId : report event name (add event name, need to notify SHAREit operation)
params : report event parameters (The parameter key name must be lowercase)
SHAREitAggregation.onEvent (context, eventId, params);
```

### 4.2 Login

#### 4.2.1 isLogin()

```
GameLoginHelper.getInstance().isLogin();
```
Return value:
 true: logged in
 false: not logged in

#### 4.2.2 userLogin()

```
SHAREitAggregation.userLogin(context, gameSecret, new 
    GameLoginHelper.OnLoginCompleteListener() {
    @Override
    public void onLoginSuccess(String userid，String username, String avatarUrl) {
    }
});
```
Parameter description：
gameSecret： Reference: 2.1 Required account application
SHAREitSDK.LoginListener ：Login callback class
onLoginSuccess： Login success Will call back 

#### 4.2.3 getUserId()

```
GameLoginHelper.getInstance().getUserId()
//returns userId if successfully logged in ; otherwise returns null.
```

#### 4.2.4 Logout()

```
GameLoginHelper.getInstance().logout();
```
Return value：
true：logout successful； 
false：logout failed

### 4.3 Ad requests and impression

> ***The unitID in the following parameters corresponds to the "Unit Space ID" generated by each advertising source and can be obtained in conjunction with the SHAREit service docker***

#### 4.3.1 Interstitial Ad

**1. loadAd()**

```
InterstitialAd.loadAd(String unitId);
```

**2. isAdReady()**

```
InterstitialAd.isAdReady(String unitId, String scenePortal)
//scenePortal: it shows how the ads scene will be displayed. String type
```
**scenePortal needs to be passed in for data analysis**

> ***This interface must be called in the main thread***

**3. showAd()**

```
//SDK will locate the existing cached object according to the unitId and impression will fail If there is no cached object
InterstitialAd.showAd(AdWrapper adWrapper, IAdShowListener adShowListener)
```
//AdShowListener specific reference: 4.3.4 Listener interface description
> ***This interface must be called in the main thread***


#### 4.3.2 Rewarded Ad

**1. loadAd()**
```
RewardedAd.loadAd(String unitId);
```

**2. isAdReady()**

```
RewardedAd.isAdReady(String unitId, String scenePortal)
//scenePortal: it shows how the ads scene will be displayed. String type
```
**scenePortal needs to be passed in for data analysis**

> ***This interface must be called in the main thread***


**3. showAd()**

```
//SDK will locate the existing cached object according to the unitId and impression will fail If there is no cached object
RewardedAd.showAd(String unitId, IAdShowListener adShowListener)
```
//IAdShowListener  specific reference: 4.3.4 Listener interface Description
> ***This interface must be called in the main thread***


**4. Incentive video guide popup display (please go through the details below and decide whether you need to use or not)**

// Use this method If app support guided popup in rewarded video and  keep on calling isRewardedAdReady
//It aims to show the ratio between the rewarded ad entrance and ad show and click

```
RewardedAd.showRewardedBadgeView(scenePortal);
//scenePortal is the scene to be displayed by the advertisement , which can be understood as : which scene is displayed for this cache check . String type
```
**scenePortal needs to be passed in for data analysis**

> ***This interface must be called in the main thread***

#### 4.3.3 Best tips for Interstitial Ads and Rewarded Ad Loading Logic

   1. **loadAd()** will be called after game starts
   2. **isRewardedAdReady()**should be used first if you want to call **showAd()**；the ads will be displayed if it returned “true” while it's recommended to call **loadAd()** if  it returned “false” 

#### 4.3.4 Listener interface intro

```
public interface IAdShowListener {
    void onAdShowFailed(String unitId, AdException adException);

    void onAdImpression(String unitId, String adSourceName);

    void onAdClicked(String unitId, String adSourceName);

    void onAdRewarded(String unitId, String adSourceName);

    void onAdClosed(String unitId, String adSourceName, boolean hasRewarded);
}
```

#### 4.3.5 Banner Ad

**1. preloadBannerAd()**

```
//preloadBannerAd() can be used between initialization and showBanner, so that ads can be displayed directly during showBanner
BannerAd.preloadBannerAd(String unitId);
```

**2. showBanner()**

```
// showBanner() could enable the request and display of Banner ad and support automatic refresh.
BannerAd.showBanner(String unitId , int gravity);//gravity : Gravity.TOP  Gravity.Buttom
BannerAd.showBanner(String unitId , Activity activity , int gravity);
BannerAd.showBanner(String unitId , ViewGroup container);
```

**3. hiddenBannerAd()**

```
// hiddenBannerAd could hide the ads and stop auto refresh
BannerAd.hiddenBannerAd();
```

### 4.4 Payment module request
Please check more details with: **https://docs.shareitpay.in**

## 5 Demo sample guide

Please check more demo details with **AggregationDemo.zip**

## 6 Note

1. For security reasons, the payment key must be stored on the server, not the client
2. If you do not need to integrate Admob or AppLovin, please comment out the corresponding dependent libraries
3. errorCode: 9016 means that after loading the ad once, the ad will be automatically requested. There is no need to call load. Subsequent calls to isRewardedAdReady return true, which can be displayed directly
4. If the code below is embeded in "build.gradle" under SUnit SDK

```
implementation fileTree(dir: 'libs', include: ['*.aar', '*.jar'])
```

## 7 Change Log

### 1.1.1.3

2020-02-11

No special steps are required to upgrade to 1.1.1.1.

### 1.1.1.1

2020-01-13

No special steps are required to upgrade to 1.1.1.1.

### 1.1.0.1

2020-01-08

No special steps are required to upgrade to 1.1.0.1.

### 1.0.9.2

2020-01-07

1. 2.1 Embedded Advertising Configuration
2. 3.2.4 Adding a Default Ad configuration file
3. Deleted automatic permission request method in 6.3 and provided permission application method in 3.8


### 1.0.8.8

2019-12-31

1. 3.5 : modify the initialization
2. 4.1: removes the gameStart and gameEnd event reporting
3. 6.3: add automatic permission request methods


### 1.0.8.4

2019-12-23

1. 3.3 SDK Network Dependence of Advertising Sources (Mopub)
2. 4.3.4 more details with banner


### 1.0.4.0

2019-11-04

1. Interface parameter description
2. Issues with read and write permissions 


### 1.0.1.0

2019-10-22

1. AppID must be applied
2. Login with  horizontal screen adaptation
3. More detaiks for  isAdReady
4. More detaiks for showAd
5. Fix bug


### 1.0.0.0

2019-09-10

1. Initial document