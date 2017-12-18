微信加强了对公众号的access_token的管理。调用接口时，请登录“微信公众平台-开发-基本配置”提前将服务器IP地址添加到IP白名单中，点击查看设置方法，否则将无法调用成功。
如果你的公众号的服务刚好有多个site提供服务，那么获取access_token和js_ticket就必须独立出来。
基于微服务的思想，使用.net领域的WCF服务实现了access_token和js_ticket的Commander。见：
https://github.com/night-king/weixinSDK/tree/master/Published/v2.0.1/Commander

使用方法：
必须把“Deepleo.Commander.exe”部署在IP白名单内的服务器上运行才能获取到access_token；
如果调用方和“Deepleo.Commander.exe”不在同一台服务器上，请配置端口访问权限。


