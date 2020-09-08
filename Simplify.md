# SDK Simplify

为了提升首次接入效率，在对广告展示收入不影响的情况拿下，可以对SDK激励视频广告场景相关接口进行简化

## [原生SDK激励视频](https://github.com/sunitsdk/SUnitDemo/wiki/%E6%BF%80%E5%8A%B1%E8%A7%86%E9%A2%91%E5%B9%BF%E5%91%8A#2-isadready)具体简化入下：

### 1.isAdReady

可以简化真实的scene与subPortal为"RWD"

```
RewardedAd.isAdReady(unitId, "RWD", "RWD");
```
使用2个参数方法也可以
```
RewardedAd.isAdReady(unitId, "RWD");
```

**特殊场景不变**

```
RewardedAd.isAdReady(unitId, ShareItAd.LOOP);
```

### 2.showRewardedBadgeView

不需要调用





## [Unity SDK 激励视频](https://github.com/sunitsdk/SUnitUnityDemo/wiki/%E6%BF%80%E5%8A%B1%E8%A7%86%E9%A2%91%E5%B9%BF%E5%91%8A#2-isrewardedadready)具体简化如下：

### 1.isRewardedAdReady

可以简化真实的scene与subPortal为"RWD"

```
shareitSDK.isRewardedAdReady(unitId, "RWD", "RWD")；
```
使用2个参数方法也可以
```
shareitSDK.isRewardedAdReady(unitId, "RWD")；
```

**特殊场景不变**

```
shareitSDK.isRewardedAdReady(unitId,SHAREitSDK.BaseNativeInterface.LOOP);
```

### 2.showRewardedBadgeView

不需要调用