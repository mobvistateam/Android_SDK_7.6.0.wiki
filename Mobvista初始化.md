## SDK的初始化
* 1.建议开发者在Application中初始化sdk，即调用
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey)
    //如果是gradle打包，修改了applicationId,请在PACKAGE_NAME_MANIFEST中输入AndroidManifest.xml中的package的值
    map.put(MobVistaConstans.PACKAGE_NAME_MANIFEST, "com.mobvista.mobvistademo");
    sdk.init(map, Application application);
```