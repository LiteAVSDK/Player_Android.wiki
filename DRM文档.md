## Android平台的数字版权管理解决方案

数字版权管理解决方案（Digital Rights Management, DRM），通过技术手段加密内容，用来控制带版权作品的使用、更改和分发，保护带版权内容的安全。适用于音乐、电影等带版权的多媒体内容。



Android SDK 可以播放云点播两种方式加密的输出：

- 1.基于 Widevine 加密的 Dash 方案
- 2.基于 SimpleAES 加密的 HLS 方案



关于 DRM 的更多详情，您可以参考此篇文档：[如何对内容做版权保护](<https://cloud.tencent.com/document/product/266/34105#.E5.95.86.E4.B8.9A.E7.BA.A7-drm>)



## 如何在Android平台使用腾讯云DRM服务

- 步骤1：集成[超级播放器 Library ](<https://cloud.tencent.com/document/product/881/20213>)到您的工程中
- 步骤2：从您的**业务后台**获取 Token

关于 Token 的内容，您可以参考此篇文档：[播放加密视频 - Token 生成](<https://cloud.tencent.com/document/product/266/34102#token-.E7.94.9F.E6.88.90>) 

- 步骤3：通过 FileId + Token 方式进行播放

```java
SuperPlayerModel model = new SuperPlayerModel();
String fileId = "15517827183920333646";
model.appId = 1253039488;
model.videoId = new SuperPlayerVideoId();
model.videoId.fileId = fileId;
model.videoId.playDefinition = "20";  // 播放模板
model.videoId.version = SuperPlayerVideoId.FILE_ID_V3; // DRM需要使用V3协议
try {
    // Token需要进行URLEncoder
    String encodedToken = URLEncoder.encode("业务下发的Token", "UTF-8");
    model.token = encodedToken;
} catch (UnsupportedEncodingException e) {
    e.printStackTrace();
}
mSuperPlayerView.playWithModel(model);
```

关于 FileId 的内容，您可以参考此篇文档：[超级播放器 - FileId 播放](<https://cloud.tencent.com/document/product/881/20213#667643674>)

关于播放模板的内容，您可以参考此篇文档：[使用播放器播放视频 - 播放模板](https://cloud.tencent.com/document/product/266/34101#.E6.92.AD.E6.94.BE.E6.A8.A1.E6.9D.BF)



播放器会根据播放模板 ID 指定的行为播放，例如当模板 ID 为 20 时，先尝试播放商业级加密的输出，若无法播放再降级播放 SimpleAES 方式加密的输出。



## 防盗链相关

关于防盗链内容，您可以参考此篇文档：[使用播放器播放视频](https://cloud.tencent.com/document/product/266/34101)

如果您需要进行防盗链加密，可参考如下调用：
```java
SuperPlayerModel model = new SuperPlayerModel();
String fileId = "15517827183920333646";
model.appId = 1253039488;
model.videoId = new SuperPlayerVideoId();
model.videoId.fileId = fileId;
model.videoId.playDefinition = "20";  // 播放模板
model.videoId.version = SuperPlayerVideoId.FILE_ID_V3; // DRM需要使用V3协议
try {
    // Token需要进行URLEncoder
    String encodedToken = URLEncoder.encode("业务下发的Token", "UTF-8");
    model.token = encodedToken;
} catch (UnsupportedEncodingException e) {
    e.printStackTrace();
}
model.videoId.timeout = "5F4F9490"; // 加密链接超时时间戳，转换为16进制小写字符串，腾讯云 CDN 服务器会根据该时间判断该链接是否有效。
model.videoId.us = "66666"; // 唯一标识请求，增加链接唯一性
model.videoId.sign = SuperPlayerSignUtils.generateSign("此处填您的key", model);// 防盗链签名. 将防盗链参数都填好之后，Android 超级播放器组件提供了防盗链自动签名的代码，可以直接调用以下代码进行签名。
mSuperPlayerView.playWithModel(model);
```

## 工程Demo下载

[Android工程Demo链接](https://github.com/tencentyun/SuperPlayer_Android.git)