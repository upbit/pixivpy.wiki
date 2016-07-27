# Sniffer for iOS 6.x - Home Tab

### Rankings

基本字段 `https://app-api.pixiv.net/v1/illust/ranking`

1. 每日：`filter=for_ios&mode=day`
1. 男性向：`filter=for_ios&mode=day_male`
1. Past-男性向：`date=2016-07-08&filter=for_ios&mode=day_male`
1. 女性向：`filter=for_ios&mode=day_female`
1. 原创：`filter=for_ios&mode=week_original`
1. 新人：`filter=for_ios&mode=week_rookie`
1. 每周：`filter=for_ios&mode=week`
1. 每月：`filter=for_ios&mode=month`
1. Past：`date=2016-07-09&filter=for_ios&mode=day`
1. Past-R18 Daily：`date=2016-07-08&filter=for_ios&mode=day_r18`
1. Past-R18 Male：`date=2016-07-08&filter=for_ios&mode=day_male_r18`
1. Past-R18 Weekly：`date=2016-07-08&filter=for_ios&mode=week_r18`
1. Past-R18G Weekly：`date=2016-07-08&filter=for_ios&mode=week_r18g`

* 漫画 `https://app-api.pixiv.net/v1/illust/ranking?filter=for_ios&mode=day_manga`
* 小说 `https://app-api.pixiv.net/v1/novel/ranking?mode=day`

### 为你推荐

1. 登录`https://app-api.pixiv.net/v1/illust/recommended?content_type=illust&filter=for_ios&include_ranking_label=true`
1. 非登录`https://app-api.pixiv.net/v1/illust/recommended-nologin?include_ranking_label=true&bookmark_illust_ids=53015970%2C58074319&content_type=illust&filter=for_ios`

* 未登录使用`bookmark_illust_ids`传递收藏作品列表

~~~
GET https://app-api.pixiv.net/v1/illust/recommended-nologin?include_ranking_label=true&bookmark_illust_ids=53015970%2C58074319&content_type=illust&filter=for_ios HTTP/1.1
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
Date: Mon, 11 Jul 2016 15:23:16 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 50051
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "illusts": [
        {
            "id": 33398960, 
            "title": "美遊さん　（ロリムズイ", 
            "type": "illust", 
            "image_urls": {
                "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2013/02/07/21/06/42/33398960_p0_square1200.jpg", 
                "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2013/02/07/21/06/42/33398960_p0_master1200.jpg", 
                "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2013/02/07/21/06/42/33398960_p0_master1200.jpg"
            }, 
            "caption": "意識して顔を大きく手足を細くしてみた小学生っぽくなったかな？　・・・難しいぜ貧乳！難しいぜロリ！", 
            "restrict": 0, 
            "user": {
                "id": 2031777, 
                "name": "ワンツーパンチ!!", 
                "account": "10293847qaz", 
                "profile_image_urls": {
                    "medium": "https://i1.pixiv.net/img55/profile/10293847qaz/7135918.jpg"
                }, 
                "is_followed": false
            }, 
            "tags": [
                {
                    "name": "プリズマ☆イリヤ"
                }, 
                {
                    "name": "美遊"
                }, 
                {
                    "name": "絵チャ"
                }, 
                {
                    "name": "美遊・エーデルフェルト"
                }, 
                {
                    "name": "TKBえろい"
                }, 
                {
                    "name": "プリズマ☆イリヤ100users入り"
                }
            ], 
            "tools": [
                "AzPainter"
            ], 
            "create_date": "2013-02-07T21:06:42+09:00", 
            "page_count": 1, 
            "width": 500, 
            "height": 570, 
            "sanity_level": 6, 
            "meta_single_page": {
                "original_image_url": "https://i1.pixiv.net/img-original/img/2013/02/07/21/06/42/33398960_p0.jpg"
            }, 
            "meta_pages": [ ], 
            "total_view": 6038, 
            "total_bookmarks": 169, 
            "is_bookmarked": false, 
            "visible": true
        }
    }
}
~~~

### Spotlight articles

~~~
GET https://app-api.pixiv.net/v1/spotlight/articles?category=all HTTP/1.1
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
Date: Wed, 27 Jul 2016 14:30:57 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 3676
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "spotlight_articles": [
        {
            "id": 1514, 
            "title": "全世界都在玩精灵宝可梦！精灵宝可梦GO的同人作品特辑", 
            "thumbnail": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/24/19/16/09/58067143_p0_master1200.jpg", 
            "article_url": "http://www.pixivision.net/zh/a/1514", 
            "publish_date": "2016-07-26T18:00:00+09:00"
        }, 
        {
            "id": 1510, 
            "title": "蕾丝的简单画法•可用于背景或线条的免费素材", 
            "thumbnail": "https://i.pximg.net/c/540x540_70/img-master/img/2011/02/02/00/26/02/16341408_p0_master1200.jpg", 
            "article_url": "http://www.pixivision.net/zh/a/1510", 
            "publish_date": "2016-07-25T18:00:00+09:00"
        }
    ], 
    "next_url": "https://app-api.pixiv.net/v1/spotlight/articles?category=all&offset=10"
}
~~~
