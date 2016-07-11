# Sniffer for iOS 6.x - New Tab

### 关注用户的新作

~~~
GET https://app-api.pixiv.net/v2/illust/follow?restrict=public HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.0.2
App-OS: ios
User-Agent: PixivIOSApp/6.0.4 (iOS 9.0.2; iPhone6,1)
Authorization: Bearer NW--szFMmKc6DuLtXI7tc6y2p3absiP3EqjUbasCy0k
App-Version: 6.0.4
Accept-Language: zh-cn

HTTP/1.1 200 OK
Server: nginx
Date: Mon, 11 Jul 2016 15:15:56 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 83660
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "illusts": [
        {
            "id": 57860709, 
            "title": "桜内梨子", 
            "type": "illust", 
            "image_urls": {
                "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/11/22/48/19/57860709_p0_square1200.jpg", 
                "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/11/22/48/19/57860709_p0_master1200.jpg", 
                "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/11/22/48/19/57860709_p0_master1200.jpg"
            }, 
            "caption": "Sakurauchi Riko R18 beastiality fanart", 
            "restrict": 0, 
            "user": {
                "id": 4338012, 
                "name": "【hews】 @hews__", 
                "account": "hews", 
                "profile_image_urls": {
                    "medium": "https://i3.pixiv.net/user-profile/img/2016/05/20/15/03/14/10955482_ac31f12ab54a78f8391b8293ee642cee_170.png"
                }, 
                "is_followed": true
            }, 
            "tags": [
                {
                    "name": "R-18"
                }, 
                {
                    "name": "桜内梨子"
                }, 
                {
                    "name": "ラブライブ!サンシャイン!!"
                }, 
                {
                    "name": "獣姦"
                }
            ], 
            "tools": [
                "Photoshop", 
                "SAI"
            ], 
            "create_date": "2016-07-11T22:48:19+09:00", 
            "page_count": 3, 
            "width": 1125, 
            "height": 825, 
            "sanity_level": 6, 
            "meta_single_page": { }, 
            "meta_pages": [
                {
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/11/22/48/19/57860709_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/11/22/48/19/57860709_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/11/22/48/19/57860709_p0_master1200.jpg", 
                        "original": "https://i2.pixiv.net/img-original/img/2016/07/11/22/48/19/57860709_p0.jpg"
                    }
                }, 
                {
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/11/22/48/19/57860709_p1_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/11/22/48/19/57860709_p1_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/11/22/48/19/57860709_p1_master1200.jpg", 
                        "original": "https://i2.pixiv.net/img-original/img/2016/07/11/22/48/19/57860709_p1.jpg"
                    }
                }, 
                {
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/11/22/48/19/57860709_p2_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/11/22/48/19/57860709_p2_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/11/22/48/19/57860709_p2_master1200.jpg", 
                        "original": "https://i2.pixiv.net/img-original/img/2016/07/11/22/48/19/57860709_p2.jpg"
                    }
                }
            ], 
            "total_view": 5836, 
            "total_bookmarks": 213, 
            "is_bookmarked": false, 
            "visible": true
        }
    ], 
    "next_url": "https://app-api.pixiv.net/v2/illust/follow?restrict=public&offset=30"
}
~~~

### 大家的新作

1. 插画：`https://app-api.pixiv.net/v1/illust/new?content_type=illust&filter=for_ios`
1. 漫画：`https://app-api.pixiv.net/v1/illust/new?content_type=manga&filter=for_ios`
1. 小说：`https://app-api.pixiv.net/v1/novel/new`

### New from My pixiv

1. 插画·漫画：`https://app-api.pixiv.net/v2/illust/mypixiv`
1. 小说：`https://app-api.pixiv.net/v1/novel/mypixiv`
