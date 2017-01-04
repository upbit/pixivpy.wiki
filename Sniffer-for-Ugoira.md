# PAPI works()

~~~json
GET https://public-api.secure.pixiv.net/v1/works/60518582.json?profile_image_sizes=px_170x170%2Cpx_50x50&include_sanity_level=true&image_sizes=px_128x128%2Cpx_480mw%2Clarge&include_stats=true HTTP/1.1
Host: public-api.secure.pixiv.net
Referer: http://spapi.pixiv-app.net/
Authorization: Bearer KUUqO9rOxFm3pDLGV07s3v2KmxCGXsg65DtbvfGQb-A
Accept-Encoding: gzip, deflate
Accept: */*
Accept-Language: zh-cn
Connection: keep-alive
Proxy-Connection: keep-alive
User-Agent: PixivIOSApp/5.8.7
~~~

~~~json
HTTP/1.1 200 OK
Server: nginx
Date: Wed, 04 Jan 2017 14:44:56 GMT
Content-Type: application/json
Content-Length: 1914
Connection: keep-alive
X-Content-Type-Options: nosniff
Vary: Accept-Encoding

{
    "status": "success", 
    "response": [
        {
            "id": 60518582, 
            "title": "Fiatな二人", 
            "caption": "映画サスペリア2の好きなシーンをデフォルメしました。
（アップ先を間違えたので再投稿です。）", 
            "tags": [
                "うごイラ", 
                "GIF", 
                "ホラー", 
                "サスペリア2", 
                "ファンアート", 
                "フィアット"
            ], 
            "tools": [
                "CLIP STUDIO PAINT"
            ], 
            "image_urls": {
                "px_128x128": "http://i3.pixiv.net/c/128x128/img-master/img/2016/12/24/09/08/39/60518582_square1200.jpg", 
                "px_480mw": "http://i3.pixiv.net/c/480x960/img-master/img/2016/12/24/09/08/39/60518582_master1200.jpg", 
                "large": "http://i3.pixiv.net/img-original/img/2016/12/24/09/08/39/60518582_ugoira0.jpg"
            }, 
            "width": 378, 
            "height": 560, 
            "stats": {
                "scored_count": 6, 
                "score": 60, 
                "views_count": 108, 
                "favorited_count": {
                    "public": 4, 
                    "private": 0
                }, 
                "commented_count": 0
            }, 
            "publicity": 0, 
            "age_limit": "all-age", 
            "created_time": "2016-12-24 09:08:39", 
            "reuploaded_time": "2016-12-24 09:08:39", 
            "user": {
                "id": 21322520, 
                "account": "user_hua5486", 
                "name": "lanpel", 
                "is_following": false, 
                "is_follower": false, 
                "is_friend": false, 
                "is_premium": null, 
                "profile_image_urls": {
                    "px_50x50": "http://i1.pixiv.net/user-profile/img/2016/12/24/02/09/13/11905500_a242db816fbd586ec4149e849a1d8962_50.png"
                }, 
                "stats": null, 
                "profile": null
            }, 
            "is_manga": false, 
            "is_liked": false, 
            "favorite_id": 2867577453, 
            "page_count": 1, 
            "book_style": "none", 
            "type": "ugoira", 
            "metadata": {
                "zip_urls": {
                    "ugoira600x600": "http://i3.pixiv.net/img-zip-ugoira/img/2016/12/24/09/08/39/60518582_ugoira600x600.zip"
                }, 
                "frames": [
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }, 
                    {
                        "delay_msec": 120
                    }, 
                    {
                        "delay_msec": 130
                    }
                ]
            }, 
            "content_type": null, 
            "sanity_level": "white"
        }
    ], 
    "count": 1
}
~~~