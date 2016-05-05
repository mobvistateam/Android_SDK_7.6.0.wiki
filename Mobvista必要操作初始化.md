##接入SDK注意事项:
* 1.导入必要jar到项目libs中
```
   mobvista_common.jar
   mobvista_download.jar(非必须)
```
* 2.配置sdk所需相关权限，如下： Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="com.android.launcher.permission.INSTALL_SHORTCUT" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

    <!-- These permissions are strongly recommended and will result in higher performance -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
* 3.配置sdk服务service，如下：
And in application tag, add the following service:'
```xml
    <!-- MobvistaSDK *begin* -->
    <service android:name="com.mobvista.msdk.shell.MVService" >
            <intent-filter>
                <action android:name="com.mobvista.msdk.download.action" />
            </intent-filter>
    </service>
    <!-- MobvistaSDK *end* -->
```
* 4.建议开发者在Application中初始化sdk，即调用
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    //如果是gradle打包，修改了applicationId,请在PACKAGE_NAME_MANIFEST中输入AndroidManifest.xml中的package的值
    map.put(MobVistaConstans.PACKAGE_NAME_MANIFEST, "com.mobvista.mobvistademo");
    sdk.init(map, Application application);
```