
### Mobvista SDK M
### V7.6.0

The "M" version of MobvistaSDK.

##SDK功能简介
* 1.SDK的广告形式,Native(原生广告)、AppWall（广告墙）、Reward（激励式视频）
* 2.native接入形式，即通过sdk的接口获取数据并且由开发者自行选择如何显示广告
* 3.nativeg聚合FaceBook广告功能,adMob广告功能
* 4.appWall广告墙聚合了大卡图聚合了FaceBook广告，adMob广告
* 5.reward用户播放万视频后给予用户奖励
* 6.reward聚合nativeX和Applovin激励性视频。
* 7.MobvistaSDK的包耦合性很低，每个广告形式对应一个jar
* 8.文件下载部分单独成jar，减小必须加入部分的体积（download.jar不是必须的加入的。返回的广告是apk的时候，没有该jar也可以下载完成，如果有该jar的时候，用户体验会更好）

##接入注意点:
* 1.导入必要jar到项目libs中
```
   mobvista_common.jar
   mobvista_download.jar(非必须)
```
* 2.配置sdk所需相关权限，如下： Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
## SDK的初始化
* 1.建议开发者在Application中初始化sdk，即调用
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    //如果是gradle打包，修改了applicationId,请在PACKAGE_NAME_MANIFEST中输入AndroidManifest.xml中的package的值
    map.put(MobVistaConstans.PACKAGE_NAME_MANIFEST, "com.mobvista.mobvistademo");
    sdk.init(map, Application application);
```
## [接入Native广告](https://github.com/mobvistateam/Android_SDK_7.6.0/wiki/Mobvista_Native)
## [接入AppWall广告](https://github.com/mobvistateam/Android_SDK_7.6.0/wiki/MobVista_AppWall)
## [接入Reward]广告](https://github.com/mobvistateam/Android_SDK_7.6.0/wiki/Mobvista_Reward)
