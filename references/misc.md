# 其他接口（收藏、专栏、消息、番剧等）

## 目录
1. [收藏夹](#收藏夹)
2. [专栏文章](#专栏文章)
3. [私信/消息](#私信消息)
4. [番剧/影视](#番剧影视)
5. [音频](#音频)

---

## 收藏夹

### 获取用户创建的收藏夹列表

> `https://api.bilibili.com/x/v3/fav/folder/created/list-all`

*请求方式：GET*
*认证：Cookie 或 APP（私密收藏夹需要）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| up_mid | num | 必要 | 目标用户 UID |
| type | num | 非必要 | 内容类型：0=全部 2=视频 |
| rid | num | 非必要 | 目标内容 ID（用于标记该内容是否在收藏夹中） |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| count | num | 收藏夹数量 |
| list | array | 收藏夹列表 |
| list[].id | num | 收藏夹 mlid |
| list[].title | str | 收藏夹标题 |
| list[].media_count | num | 内容数量 |
| list[].attr | num | 属性（bit0: 0=公开 1=私密，bit1: 是否默认） |
| list[].fav_state | num | 目标内容是否在此收藏夹中（0/1） |

### 获取收藏夹内容列表

> `https://api.bilibili.com/x/v3/fav/resource/list`

*请求方式：GET*
*认证：Cookie 或 APP（私密需登录）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| media_id | num | 必要 | 收藏夹 mlid |
| tid | num | 非必要 | 分区过滤，0=全部 |
| keyword | str | 非必要 | 搜索关键词 |
| order | str | 非必要 | 排序：`mtime`=最近收藏 `view`=最多播放 `pubtime`=最新投稿 |
| ps | num | 必要 | 每页数量（1-20） |
| pn | num | 非必要 | 页码，默认 1 |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| info | obj | 收藏夹元信息 |
| medias | array | 内容列表 |
| has_more | bool | 是否有更多 |
| medias[].id | num | 内容 ID（avid/auid） |
| medias[].type | num | 2=视频 12=音频 21=合集 |
| medias[].title | str | 标题 |
| medias[].bvid | str | BV 号 |
| medias[].cover | str | 封面 |
| medias[].upper | obj | UP 主信息 |
| medias[].cnt_info | obj | 统计（collect/play/danmaku） |
| medias[].fav_time | num | 收藏时间戳 |
| medias[].attr | num | 0=正常 9=UP主删除 1=其他原因删除 |

### 获取收藏夹元信息

> `https://api.bilibili.com/x/v3/fav/folder/info`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| media_id | num | 必要 | 收藏夹 mlid |

### 获取用户收藏的（订阅的）收藏夹

> `https://api.bilibili.com/x/v3/fav/folder/collected/list`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| up_mid | num | 必要 | 用户 UID |
| ps | num | 必要 | 每页数量（1-70） |
| pn | num | 必要 | 页码 |
| platform | str | 非必要 | `"web"` 可包含视频合集 |

**Python 示例（获取用户全部收藏夹和内容）：**
```python
def get_user_favorites(mid: int, sessdata: str = None) -> dict:
    """获取用户所有收藏夹及其内容"""
    cookies = {"SESSDATA": sessdata} if sessdata else {}

    # 1. 获取收藏夹列表
    resp = requests.get(
        "https://api.bilibili.com/x/v3/fav/folder/created/list-all",
        params={"up_mid": mid},
        headers=HEADERS, cookies=cookies,
    )
    folders = resp.json()["data"]["list"] or []

    result = {}
    for folder in folders:
        mlid = folder["id"]
        title = folder["title"]
        # 2. 获取每个收藏夹的内容
        medias = []
        pn = 1
        while True:
            resp = requests.get(
                "https://api.bilibili.com/x/v3/fav/resource/list",
                params={"media_id": mlid, "ps": 20, "pn": pn},
                headers=HEADERS, cookies=cookies,
            )
            data = resp.json()["data"]
            items = data.get("medias") or []
            medias.extend(items)
            if not data.get("has_more"):
                break
            pn += 1
            time.sleep(0.3)
        result[title] = medias
    return result
```

---

## 专栏文章

### 获取专栏内容

> `https://api.bilibili.com/x/article/view`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| id | num | 必要 | 专栏 cvid |

### 获取专栏元信息

> `https://api.bilibili.com/x/article/viewinfo`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| id | num | 必要 | 专栏 cvid |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| title | str | 标题 |
| banner_url | str | 横幅 URL |
| mid | num | 作者 UID |
| author_name | str | 作者昵称 |
| origin_image_urls | array | 原图 URL 列表 |
| stats | obj | 统计（view/favorite/like/reply/share/coin） |
| publish_time | num | 发布时间戳 |
| categories | array | 分类信息 |

### 获取用户专栏列表

> `https://api.bilibili.com/x/article/articles`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| mid | num | 必要 | 用户 UID |
| pn | num | 非必要 | 页码，默认 1 |
| ps | num | 非必要 | 每页数量，默认 30 |
| sort | str | 非必要 | `publish_time`=最新 `view`=最多阅读 `fav`=最多收藏 |

---

## 私信/消息

### 获取未读消息数

> `https://api.bilibili.com/x/msgfeed/unread`

*请求方式：GET*
*认证：Cookie（SESSDATA）*

返回各类未读消息数量（回复、@、点赞、系统通知等）。

### 获取私信列表

> `https://api.vc.bilibili.com/svr_sync/v1/svr_sync/fetch_session_msgs`

*请求方式：GET*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| talker_id | num | 必要 | 对方 UID |
| session_type | num | 必要 | 1=私信 |
| size | num | 非必要 | 消息数量 |

### 发送私信

> `https://api.vc.bilibili.com/web_im/v1/web_im/send_msg`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| msg[sender_uid] | num | 必要 | 发送者 UID |
| msg[receiver_id] | num | 必要 | 接收者 UID |
| msg[receiver_type] | num | 必要 | 1=私信 |
| msg[msg_type] | num | 必要 | 1=文字 2=图片 |
| msg[content] | str | 必要 | JSON 字符串，如 `{"content":"你好"}` |
| csrf | str | 必要 | bili_jct |
| csrf_token | str | 必要 | bili_jct |

---

## 番剧/影视

### 获取番剧信息

> `https://api.bilibili.com/pgc/view/web/season`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| season_id | num | 二选一 | 番剧 ssid |
| ep_id | num | 二选一 | 单集 epid |

**响应 `result` 字段（注意：番剧接口用 result 而非 data）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| title | str | 番剧标题 |
| evaluate | str | 简介 |
| cover | str | 封面 |
| stat | obj | 统计（views/danmakus/favorites/likes/coins） |
| episodes | array | 正片列表 |
| episodes[].ep_id | num | 单集 ID |
| episodes[].title | str | 集标题 |
| episodes[].cid | num | cid |
| episodes[].bvid | str | BV 号 |
| seasons | array | 系列信息 |

### 获取番剧播放地址

> `https://api.bilibili.com/pgc/player/web/playurl`

*请求方式：GET*
*认证：Cookie（大会员内容需要）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| ep_id | num | 必要 | 单集 epid |
| cid | num | 必要 | cid |
| qn | num | 非必要 | 画质 |
| fnval | num | 非必要 | 流格式（16=DASH） |

---

## 音频

### 获取音频信息

> `https://www.bilibili.com/audio/music-service-c/web/song/info`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| sid | num | 必要 | 音频 auid |

### 获取音频播放地址

> `https://api.bilibili.com/audio/music-service-c/url`

*请求方式：GET*
*认证：Cookie（高品质需登录）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| sid | num | 必要 | 音频 auid |
| privilege | num | 非必要 | 音质（0=128K 1=192K 2=320K/FLAC） |
