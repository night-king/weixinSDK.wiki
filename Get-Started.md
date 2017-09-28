**1.下载源代码：**

(1)直接下载ZIP包: [点击下载](https://github.com/night-king/weixinSDK/archive/master.zip)

(2)Git “clone https://github.com/night-king/weixinSDK”


**2.打开解决方案“WeixinSDK.sln”：**

需要Vistual studio 2010以及以上版本，安装.net framework4.0 ,ASP.net MVC 4.0.0。


**3.填写配置：**

打开Deepleo.Web/Web.config，填写

(1)Domain：网站域名，必须80端口，不要以/结尾，注意：域名要备案；

(2)Token：微信Token，在公众号后台设置；

(3)EncodingAESKey：微信消息体加密对应的EncodingAESKey；

(4)AppID:微信公众号AppId，在公众号后台查看；

(5)AppSecret:微信公众号AppSecret，在公众号后台查看，可修改；


**4.部署：**

上传到服务器，部署至IIS。


**5.大功告成。**


