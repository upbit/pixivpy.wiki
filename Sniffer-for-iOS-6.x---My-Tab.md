# Sniffer for iOS 6.x - My Tab

### 你的 - 你的作品

~~~
GET https://app-api.pixiv.net/v1/user/illusts?user_id=4102577&type=illust HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:21:21 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 30
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{"illusts":[],"next_url":null}
~~~

### 你的 - 收集

1. 插画·漫画：`https://app-api.pixiv.net/v1/user/bookmarks/illust?user_id=4102577&restrict=public`
1. 插画·漫画（私有）：`https://app-api.pixiv.net/v1/user/bookmarks/illust?user_id=4102577&restrict=private`
1. 小说：`https://app-api.pixiv.net/v1/user/bookmarks/novel?user_id=4102577&restrict=public`

~~~
GET https://app-api.pixiv.net/v1/user/bookmarks/illust?user_id=4102577&restrict=public HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:22:24 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 52966
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "illusts": [
        {
            "id": 54586083, 
            "title": "謹賀新年", 
            "type": "illust", 
            "image_urls": {
                "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/01/07/15/21/44/54586083_p0_square1200.jpg", 
                "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/01/07/15/21/44/54586083_p0_master1200.jpg", 
                "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/01/07/15/21/44/54586083_p0_master1200.jpg"
            }, 
            "caption": "明けましておめでとうございます！ちょっと遅めのあけおめ絵です...今年もよろしくお願いいたします。", 
            "restrict": 0, 
            "user": {
                "id": 1426321, 
                "name": "くろでこ", 
                "account": "kurodeko", 
                "profile_image_urls": {
                    "medium": "https://i2.pixiv.net/user-profile/img/2016/01/07/15/31/42/10348789_3d71b734875ee99aeaad7e5cf3894eb6_170.png"
                }, 
                "is_followed": false
            }, 
            "tags": [
                {
                    "name": "オリジナル"
                }, 
                {
                    "name": "お正月"
                }, 
                {
                    "name": "オリジナル1000users入り"
                }
            ], 
            "tools": [
                "SAI"
            ], 
            "create_date": "2016-01-07T15:21:44+09:00", 
            "page_count": 1, 
            "width": 1200, 
            "height": 1697, 
            "sanity_level": 2, 
            "meta_single_page": {
                "original_image_url": "https://i4.pixiv.net/img-original/img/2016/01/07/15/21/44/54586083_p0.png"
            }, 
            "meta_pages": [ ], 
            "total_view": 51551, 
            "total_bookmarks": 1501, 
            "is_bookmarked": true, 
            "visible": true
        }
    ], 
    "next_url": "https://app-api.pixiv.net/v1/user/bookmarks/illust?user_id=4102577&restrict=public&max_bookmark_id=1175565391"
}
~~~

### 你的 - 书签

~~~
GET https://app-api.pixiv.net/v1/novel/markers HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:31:24 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 29
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{"novels":[],"next_url":null}
~~~

### 你的 - Following

~~~
GET https://app-api.pixiv.net/v1/user/following?user_id=4102577&restrict=public HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:33:27 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 220347
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "user_previews": [
        {
            "user": {
                "id": 660788, 
                "name": "swd3e2", 
                "account": "swd3e2", 
                "profile_image_urls": {
                    "medium": "https://i3.pixiv.net/user-profile/img/2016/03/24/22/59/20/10710018_5f0becdb366368a8ffd34ca47839a0a2_170.png"
                }, 
                "comment": "遇事不快发个图。
PS：近期恶意用户略多，故暂不接受好友申请，见谅。", 
                "is_followed": true
            }, 
            "illusts": [
                {
                    "id": 57792932, 
                    "title": "D：", 
                    "type": "illust", 
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/08/00/00/16/57792932_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/08/00/00/16/57792932_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/08/00/00/16/57792932_p0_master1200.jpg"
                    }, 
                    "caption": "", 
                    "restrict": 0, 
                    "user": {
                        "id": 660788, 
                        "name": "swd3e2", 
                        "account": "swd3e2", 
                        "profile_image_urls": {
                            "medium": "https://i3.pixiv.net/user-profile/img/2016/03/24/22/59/20/10710018_5f0becdb366368a8ffd34ca47839a0a2_170.png"
                        }, 
                        "is_followed": true
                    }, 
                    "tags": [
                        {
                            "name": "ディーグレイマン"
                        }, 
                        {
                            "name": "D.Gray-man"
                        }, 
                        {
                            "name": "アレン"
                        }, 
                        {
                            "name": "アレン・ウォーカー"
                        }, 
                        {
                            "name": "ネア"
                        }, 
                        {
                            "name": "Dグレ1000users入り"
                        }
                    ], 
                    "tools": [
                        "Photoshop", 
                        "SAI"
                    ], 
                    "create_date": "2016-07-08T00:00:16+09:00", 
                    "page_count": 1, 
                    "width": 980, 
                    "height": 1610, 
                    "sanity_level": 2, 
                    "meta_single_page": {
                        "original_image_url": "https://i1.pixiv.net/img-original/img/2016/07/08/00/00/16/57792932_p0.jpg"
                    }, 
                    "meta_pages": [ ], 
                    "total_view": 44656, 
                    "total_bookmarks": 3182, 
                    "is_bookmarked": false, 
                    "visible": true
                }, 
                {
                    "id": 57707529, 
                    "title": "RE:0", 
                    "type": "illust", 
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/03/00/00/09/57707529_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/03/00/00/09/57707529_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/03/00/00/09/57707529_p0_master1200.jpg"
                    }, 
                    "caption": "2小时速涂<br />PS：发图只为交流用，有实际意义的建议大欢迎，但诸如刷“国人真多XXX”之类的歧视性评论一经发现立刻拉黑，抱歉。", 
                    "restrict": 0, 
                    "user": {
                        "id": 660788, 
                        "name": "swd3e2", 
                        "account": "swd3e2", 
                        "profile_image_urls": {
                            "medium": "https://i3.pixiv.net/user-profile/img/2016/03/24/22/59/20/10710018_5f0becdb366368a8ffd34ca47839a0a2_170.png"
                        }, 
                        "is_followed": true
                    }, 
                    "tags": [
                        {
                            "name": "女の子"
                        }, 
                        {
                            "name": "Re:ゼロから始める異世界生活"
                        }, 
                        {
                            "name": "エミリア"
                        }, 
                        {
                            "name": "レム"
                        }, 
                        {
                            "name": "レム(リゼロ)"
                        }, 
                        {
                            "name": "ラム"
                        }, 
                        {
                            "name": "ラム(リゼロ)"
                        }, 
                        {
                            "name": "リゼロ10000users入り"
                        }
                    ], 
                    "tools": [
                        "Photoshop", 
                        "SAI"
                    ], 
                    "create_date": "2016-07-03T00:00:09+09:00", 
                    "page_count": 1, 
                    "width": 1890, 
                    "height": 1134, 
                    "sanity_level": 2, 
                    "meta_single_page": {
                        "original_image_url": "https://i2.pixiv.net/img-original/img/2016/07/03/00/00/09/57707529_p0.jpg"
                    }, 
                    "meta_pages": [ ], 
                    "total_view": 138906, 
                    "total_bookmarks": 11681, 
                    "is_bookmarked": false, 
                    "visible": true
                }, 
                {
                    "id": 57687478, 
                    "title": "-天秤の決意-", 
                    "type": "illust", 
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/02/00/00/36/57687478_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/02/00/00/36/57687478_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/02/00/00/36/57687478_p0_master1200.jpg"
                    }, 
                    "caption": "「我的要求只有一个，公平。」", 
                    "restrict": 0, 
                    "user": {
                        "id": 660788, 
                        "name": "swd3e2", 
                        "account": "swd3e2", 
                        "profile_image_urls": {
                            "medium": "https://i3.pixiv.net/user-profile/img/2016/03/24/22/59/20/10710018_5f0becdb366368a8ffd34ca47839a0a2_170.png"
                        }, 
                        "is_followed": true
                    }, 
                    "tags": [
                        {
                            "name": "女の子"
                        }, 
                        {
                            "name": "Re:ゼロから始める異世界生活"
                        }, 
                        {
                            "name": "エミリア"
                        }, 
                        {
                            "name": "リゼロ5000users入り"
                        }
                    ], 
                    "tools": [
                        "Photoshop", 
                        "SAI"
                    ], 
                    "create_date": "2016-07-02T00:00:36+09:00", 
                    "page_count": 1, 
                    "width": 1134, 
                    "height": 2120, 
                    "sanity_level": 2, 
                    "meta_single_page": {
                        "original_image_url": "https://i3.pixiv.net/img-original/img/2016/07/02/00/00/36/57687478_p0.jpg"
                    }, 
                    "meta_pages": [ ], 
                    "total_view": 81877, 
                    "total_bookmarks": 6740, 
                    "is_bookmarked": false, 
                    "visible": true
                }
            ], 
            "novels": [ ]
        }
    ], 
    "next_url": "https://app-api.pixiv.net/v1/user/following?user_id=4102577&restrict=public&offset=30"
}
~~~

### 你的 - Followers

~~~
GET https://app-api.pixiv.net/v1/user/follower?user_id=4102577&filter=for_ios HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:41:04 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 36
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{"user_previews":[],"next_url":null}
~~~

### 你的 - 好P友

~~~
GET https://app-api.pixiv.net/v1/user/mypixiv?user_id=4102577 HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:41:29 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 36
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{"user_previews":[],"next_url":null}
~~~

### 你的 - 设置/黑名单用户

~~~
GET https://app-api.pixiv.net/v1/user/list?user_ids=&filter=for_ios HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 14:18:47 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 12
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{"users":[]}
~~~

### Add/Del Following

~~~
POST https://app-api.pixiv.net/v1/user/follow/add HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Proxy-Connection: keep-alive
App-OS: ios
Accept-Language: zh-cn
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 30
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Connection: keep-alive
App-OS-Version: 9.0.2

user_id=660788&restrict=public
~~~

~~~
POST https://app-api.pixiv.net/v1/user/follow/delete HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Authorization: Bearer 5i5Xdt-nPdSvmlkkdJpi9mG09dX0eTUa24zGBC20oSo
App-Version: 6.0.4
Proxy-Connection: keep-alive
App-OS: ios
Accept-Language: zh-cn
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 14
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Connection: keep-alive
App-OS-Version: 9.0.2

user_id=660788
~~~