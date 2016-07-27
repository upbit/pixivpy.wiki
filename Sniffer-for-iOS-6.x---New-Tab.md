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

### 查看推荐作家

~~~
GET https://app-api.pixiv.net/v1/user/recommended?filter=for_ios HTTP/1.1
Host: app-api.pixiv.net
Accept: */*
Connection: keep-alive
Proxy-Connection: keep-alive
App-OS-Version: 9.3.3
App-OS: ios
User-Agent: PixivIOSApp/6.0.8 (iOS 9.3.3; iPhone6,1)
Accept-Language: zh-cn
App-Version: 6.0.8
Accept-Encoding: gzip, deflate

HTTP/1.1 200 OK
Server: nginx
Date: Wed, 27 Jul 2016 14:21:51 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 257736
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "user_previews": [
        {
            "user": {
                "id": 35907, 
                "name": "卵の黄身", 
                "account": "sassafras104", 
                "profile_image_urls": {
                    "medium": "https://i1.pixiv.net/user-profile/img/2014/12/15/01/26/38/8724088_6cf48a63bc4364a1d87ec4ae6a13e847_170.jpg"
                }, 
                "is_followed": false
            }, 
            "illusts": [
                {
                    "id": 56579574, 
                    "title": "魔王殺しの竜騎士2", 
                    "type": "illust", 
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/04/28/22/27/55/56579574_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/04/28/22/27/55/56579574_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/04/28/22/27/55/56579574_p0_master1200.jpg"
                    }, 
                    "caption": "HJ NOVELSから発売された鷹山誠一先生の「魔王殺しの竜騎士」2巻の挿絵を担当させていただきました。<br /><a href=\"http://hobbyjapan.co.jp/hjnovels/lineup/detail/36.html\" target=\"_blank\">http://hobbyjapan.co.jp/hjnovels/lineup/detail/36.html</a><br />宜しくお願い致します。", 
                    "restrict": 0, 
                    "user": {
                        "id": 35907, 
                        "name": "卵の黄身", 
                        "account": "sassafras104", 
                        "profile_image_urls": {
                            "medium": "https://i1.pixiv.net/user-profile/img/2014/12/15/01/26/38/8724088_6cf48a63bc4364a1d87ec4ae6a13e847_170.jpg"
                        }, 
                        "is_followed": false
                    }, 
                    "tags": [
                        {
                            "name": "HJノベルス"
                        }, 
                        {
                            "name": "仕事絵"
                        }
                    ], 
                    "tools": [
                        "SAI"
                    ], 
                    "create_date": "2016-04-28T22:27:55+09:00", 
                    "page_count": 1, 
                    "width": 680, 
                    "height": 1000, 
                    "sanity_level": 2, 
                    "meta_single_page": {
                        "original_image_url": "https://i3.pixiv.net/img-original/img/2016/04/28/22/27/55/56579574_p0.jpg"
                    }, 
                    "meta_pages": [ ], 
                    "total_view": 11961, 
                    "total_bookmarks": 157, 
                    "is_bookmarked": false, 
                    "visible": true
                }, 
                {
                    "id": 53542972, 
                    "title": "コミティア１１４新刊", 
                    "type": "illust", 
                    "image_urls": {
                        "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2015/11/14/09/53/46/53542972_p0_square1200.jpg", 
                        "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2015/11/14/09/53/46/53542972_p0_master1200.jpg", 
                        "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2015/11/14/09/53/46/53542972_p0_master1200.jpg"
                    }, 
                    "caption": "明日のコミティア１１４に　と１０ａ　ほむら屋★プレアデス　で出ます<br />新刊は珍しくノットえろ本です<br />アレな女の子たちがイチャイチャするだけの本です<br />既刊「マジカルニップルキッス４（<strong><a href=\"pixiv://illusts/51955087\">illust/51955087</a></strong>）」もスペースに置いてます<br />よろしくおねがいしますー", 
                    "restrict": 0, 
                    "user": {
                        "id": 4520, 
                        "name": "焔すばる", 
                        "account": "namennnayo", 
                        "profile_image_urls": {
                            "medium": "https://i1.pixiv.net/user-profile/img/2012/02/15/15/35/02/4211900_4a3b9455935f2831d4d72f56861bee2f_170.jpg"
                        }, 
                        "is_followed": false
                    }, 
                    "tags": [
                        {
                            "name": "百合"
                        }, 
                        {
                            "name": "コミティア114"
                        }, 
                        {
                            "name": "僧侶"
                        }, 
                        {
                            "name": "オリジナル500users入り"
                        }, 
                        {
                            "name": "百合500users入り"
                        }
                    ], 
                    "tools": [
                        "Photoshop", 
                        "CLIP STUDIO PAINT"
                    ], 
                    "create_date": "2015-11-14T09:53:46+09:00", 
                    "page_count": 5, 
                    "width": 840, 
                    "height": 1200, 
                    "sanity_level": 2, 
                    "meta_single_page": { }, 
                    "meta_pages": [
                        {
                            "image_urls": {
                                "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2015/11/14/09/53/46/53542972_p0_square1200.jpg", 
                                "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2015/11/14/09/53/46/53542972_p0_master1200.jpg", 
                                "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2015/11/14/09/53/46/53542972_p0_master1200.jpg", 
                                "original": "https://i1.pixiv.net/img-original/img/2015/11/14/09/53/46/53542972_p0.jpg"
                            }
                        }, 
                        {
                            "image_urls": {
                                "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2015/11/14/09/53/46/53542972_p1_square1200.jpg", 
                                "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2015/11/14/09/53/46/53542972_p1_master1200.jpg", 
                                "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2015/11/14/09/53/46/53542972_p1_master1200.jpg", 
                                "original": "https://i1.pixiv.net/img-original/img/2015/11/14/09/53/46/53542972_p1.jpg"
                            }
                        }
                    ], 
                    "total_view": 63340, 
                    "total_bookmarks": 900, 
                    "is_bookmarked": false, 
                    "visible": true
                }
            ], 
            "novels": [ ]
        }
    ], 
    "next_url": "https://app-api.pixiv.net/v1/user/recommended?filter=for_ios&offset=30"
}
~~~
