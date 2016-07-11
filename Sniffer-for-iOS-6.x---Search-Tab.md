# Sniffer for iOS 6.x - Search Tab

### 标签趋势

~~~
GET https://app-api.pixiv.net/v1/trending-tags/illust?filter=for_ios HTTP/1.1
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
Date: Mon, 11 Jul 2016 15:37:20 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 109819
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "trend_tags": [
        {
            "tag": "少女", 
            "illust": {
                "id": 57808781, 
                "title": "芜！", 
                "type": "illust", 
                "image_urls": {
                    "square_medium": "https://i.pximg.net/c/360x360_70/img-master/img/2016/07/09/00/15/53/57808781_p0_square1200.jpg", 
                    "medium": "https://i.pximg.net/c/540x540_70/img-master/img/2016/07/09/00/15/53/57808781_p0_master1200.jpg", 
                    "large": "https://i.pximg.net/c/600x1200_90/img-master/img/2016/07/09/00/15/53/57808781_p0_master1200.jpg"
                }, 
                "caption": "！", 
                "restrict": 0, 
                "user": {
                    "id": 9580845, 
                    "name": "Magicians", 
                    "account": "zhkahogigzkh", 
                    "profile_image_urls": {
                        "medium": "https://i1.pixiv.net/user-profile/img/2016/04/08/23/55/16/10781688_5e77417c9e9871ef7edf10dc2cda76dc_170.png"
                    }, 
                    "is_followed": false
                }, 
                "tags": [
                    {
                        "name": "少女"
                    }, 
                    {
                        "name": "女子"
                    }, 
                    {
                        "name": "刀"
                    }, 
                    {
                        "name": "女の子"
                    }, 
                    {
                        "name": "オリジナル"
                    }
                ], 
                "tools": [
                    "Photoshop", 
                    "SAI"
                ], 
                "create_date": "2016-07-09T00:15:53+09:00", 
                "page_count": 1, 
                "width": 1311, 
                "height": 784, 
                "sanity_level": 2, 
                "meta_single_page": {
                    "original_image_url": "https://i2.pixiv.net/img-original/img/2016/07/09/00/15/53/57808781_p0.jpg"
                }, 
                "meta_pages": [ ], 
                "total_view": 11951, 
                "total_bookmarks": 904, 
                "is_bookmarked": false, 
                "visible": true
            }
        }
    ]
}
~~~

### 搜索 - 少女

1. 按更新顺序：`https://app-api.pixiv.net/v1/search/illust?search_target=partial_match_for_tags&sort=date_desc&word=%E5%B0%91%E5%A5%B3&filter=for_ios`
1. 按旧到新顺序：`GET https://app-api.pixiv.net/v1/search/illust?search_target=partial_match_for_tags&sort=date_asc&word=%E5%B0%91%E5%A5%B3&filter=for_ios`

### 搜索(旧版)

1. 按照新顺序：`https://public-api.secure.pixiv.net/v1/search/works.json?image_sizes=px_128x128%2Cpx_480mw%2Clarge&period=all&include_stats=true&page=1&order=desc&q=%E5%A5%B3%E3%81%AE%E5%AD%90&sort=date&profile_image_sizes=px_170x170%2Cpx_50x50&mode=exact_tag&include_sanity_level=true&per_page=30`
1. 旧顺序：`https://public-api.secure.pixiv.net/v1/search/works.json?image_sizes=px_128x128%2Cpx_480mw%2Clarge&period=all&include_stats=true&page=1&order=asc&q=%E5%A5%B3%E3%81%AE%E5%AD%90&sort=date&profile_image_sizes=px_170x170%2Cpx_50x50&mode=exact_tag&include_sanity_level=true&per_page=30`
1. **人气顺序**：`https://public-api.secure.pixiv.net/v1/search/works.json?image_sizes=px_128x128%2Cpx_480mw%2Clarge&period=all&include_stats=true&page=1&order=desc&q=%E5%A5%B3%E3%81%AE%E5%AD%90&sort=popular&profile_image_sizes=px_170x170%2Cpx_50x50&mode=exact_tag&include_sanity_level=true&per_page=30`
