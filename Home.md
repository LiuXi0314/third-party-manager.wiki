基本使用指南
==================
1. 注入Application:

```
    TPManager.get().register(Application app);
```
2. 注入第三方平台参数，同时初始化:

```
TPManager.get().inject(object);
```

**eg:**

```
//1.实现WXDelegate接口
public class WXConfig implements WXDelegate {

    @Override
    public String APP_KEY() {
        return "*****";
    }

    @Override
    public String SCOPE() {
        return "******";
    }

    @Override
    public void wechatNotInstalled() {
        //未安装的提示
    }

}
//2.将其注入TPManager
TPManager.get().inject(new WXConfig());//注入微信参数
```
3.实现第三方平台的指定功能，具体事项参照右侧文档

**eg:**

[微信文档](https://github.com/LiuXi0314/third-party-manager/wiki/%E5%BE%AE%E4%BF%A1%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)