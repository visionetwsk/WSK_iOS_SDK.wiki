## 上传证书
在 微上客管理 Portal 上，针对某应用程序，上传上面步骤得到 .p12 证书文件。这是 iOS SDK 能够接收到苹果推送消息的必要步骤。

* 登录微上客 Portal   
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk0.png)

* 如果还没有添加手机端渠道，需要添加该类型渠道,在左边菜单选择 配置 -> 渠道管理 -> 添加消息渠道 进入添加渠道页面
> 如果已经添加手机渠道，则忽略创建渠道的步骤，直接进入添加App的操作   

![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk1.png)

* 选择手机渠道  
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk2.png)

* 填写渠道名称，以及其他配置信息，完成添加手机渠道操作  
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk3.png)

* 添加一个新APP, 在左边菜单选择 配置 -> App Sdk设置 -> 选择刚才创建的手机渠道 -> 添加一个新APP，进入APP添加和证书上传页面  
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk4.png)

* 选择iOS 平台，填写APP名称、Bundle ID，上传相应APP的P12证书。
  推送环境如果选择生产环境，则推送时会选择APNs正式证书，反之为开发证书
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk5.png)

* 如果证书制作过程中有设置密码，则需要填写证书密码  
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk6.png)

* 如下图所示，集成iOS 微上客 SDK 所需的AppKey以及AppName
![WSK_SDK_iOS](https://raw.githubusercontent.com/visionetwsk/Resource/master/image/wsk7.png)
