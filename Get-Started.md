**1.下载源代码：**

(1)直接下载ZIP包: [点击下载](https://github.com/night-king/weixinSDK/archive/master.zip)

(2)Git “ clone https://github.com/night-king/weixinSDK ”


**2.打开解决方案“WeixinSDK.sln”：**

需要Vistual studio 2010以及以上版本，安装.net framework4.0 ,ASP.net MVC 4.0.0。


**3.部署：**

右键点击Deepleo.Web，然后选择发布，将发布成功的文件上传到服务器，部署至IIS。

**4.开发模式配置**

(1)域名设置

登录公众号后台，点击左侧菜单的 “设置”=》“公众号设置” =》“功能设置”，设置“业务域名”、“Js安全域名”、“网页授权域名”。

(2)基本配置
点击左侧菜单的 “开发” =》 “基本配置” ， 获取 “开发者ID（AppId）”、 “开发者秘钥（AppSecret）” 。

**注意：一定要设置IP白名单为您的服务器公网IP，否则无法获取access_token。**

将AppId、AppSecret填写到Deepleo.Web/Web.config

(3)启用开发模式

URL填写：{你的域名}/weixin，这个对应Deepleo.Web/Controllers/WeixinController/Index;

Token和EncodingAESKey自己编一个即可；

**注意：然后在点击提交按钮之前，把以上信息更新到Web.config中去。**

提交后显示成功则表示配置没有问题。然后不要忘记还需要点击“启用”。

(4)测试

打开微信公众号，输入文字：“Hello”,公众号返回：“欢迎使用，您输入了：Hello”，则表示开发模式配置成功。


**5.大功告成。**


