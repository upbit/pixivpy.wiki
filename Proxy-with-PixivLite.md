发现PixivLite可以直接免翻Q，实现pixiv的浏览。自从P站被墙后，API都处于半停止状态(主要是(lan)...挂代理后无法抓包)，有这种代理的话调起来也简单些。

PixivLite实现主要依赖于以下几点：

> 1. 通过 http://api.pixivlite.com/index.php/index/index/config 查询各P站服务的实际IP(实际看主要是`i.pximg.net`)
> 2. 通过`app.pixivlite.com/index.php`进行鉴权代理(非常不安全，帐号密码都是明文发送的，见下**查询用户名密码**)
> 3. 通过`app-api.pixivlite.com`代理各种AppAPI

下面是一些请求的例子：

***

## 无需登录接口

1. 查询DNS: http://api.pixivlite.com/index.php/index/index/config
1. 浏览作品: http://app-api.pixivlite.com/v1/walkthrough/illusts
1. 查询用户名密码: http://api.pixivlite.com/index.php/user/index/getDeviceToken?account=username

最后这个接口很无语，登录一次后你的账号名密码，可以明文的从这个接口获取到

## 登录验证

```

```
