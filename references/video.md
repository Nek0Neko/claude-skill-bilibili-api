# 视频接口

## 目录
1. [获取视频基本信息](#获取视频基本信息)
2. [获取视频超详细信息](#获取视频超详细信息)
3. [视频操作（点赞/投币/收藏/分享）](#视频操作)
4. [获取视频播放地址](#获取视频播放地址)

---

## 获取视频基本信息

> `https://api.bilibili.com/x/web-interface/view`

*请求方式：GET*

另有 Wbi 版本：`/x/web-interface/wbi/view`（限制/私密视频需要）

**参数：**

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| aid | num | 二选一 | AV 号 |
| bvid | str | 二选一 | BV 号 |

**认证：** 无需（限制视频需 Cookie SESSDATA）

**错误码：** `-400` 请求错误，`-403` 权限不足，`-404` 视频不存在，`62002` 不可见，`62004` 审核中

**响应 `data` 主要字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| bvid | str | BV 号 |
| aid | num | AV 号 |
| videos | num | 分P数 |
| tid | num | 分区 ID |
| tname | str | 分区名 |
| copyright | num | 1=自制 2=转载 |
| pic | str | 封面 URL |
| title | str | 标题 |
| pubdate | num | 发布时间戳 |
| ctime | num | 上传时间戳 |
| desc | str | 简介 |
| duration | num | 总时长（秒） |
| owner | obj | UP 主信息 |
| owner.mid | num | UP 主 UID |
| owner.name | str | UP 主昵称 |
| owner.face | str | UP 主头像 URL |
| stat | obj | 统计数据 |
| stat.view | num | 播放量 |
| stat.danmaku | num | 弹幕数 |
| stat.reply | num | 评论数 |
| stat.favorite | num | 收藏数 |
| stat.coin | num | 投币数 |
| stat.share | num | 分享数 |
| stat.like | num | 点赞数 |
| cid | num | 第一P的 cid |
| dimension | obj | 分辨率 {width, height, rotate} |
| pages | array | 分P列表 |
| pages[].cid | num | 分P的 cid |
| pages[].page | num | 分P序号 |
| pages[].part | str | 分P标题 |
| pages[].duration | num | 分P时长（秒） |
| subtitle | obj | 字幕信息 |
| staff | array | 合作成员（联合投稿时） |
| ugc_season | obj | 视频合集信息 |

**Python 示例：**
```python
import requests

resp = requests.get(
    "https://api.bilibili.com/x/web-interface/view",
    params={"bvid": "BV1xx411c7mD"},
    headers=HEADERS,
)
data = resp.json()["data"]
print(f"标题: {data['title']}")
print(f"播放: {data['stat']['view']}, 弹幕: {data['stat']['danmaku']}")
print(f"分P数: {data['videos']}, 总时长: {data['duration']}s")
for p in data["pages"]:
    print(f"  P{p['page']}: {p['part']} (cid={p['cid']}, {p['duration']}s)")
```

**curl：**
```bash
curl -G 'https://api.bilibili.com/x/web-interface/view' \
  --data-urlencode 'bvid=BV1xx411c7mD'
```

---

## 获取视频超详细信息

> `https://api.bilibili.com/x/web-interface/view/detail`

*请求方式：GET*

返回视频信息 + UP 主卡片 + 标签 + 热评 + 推荐视频。

**参数：**

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| aid | num | 二选一 | AV 号 |
| bvid | str | 二选一 | BV 号 |
| need_elec | num | 非必要 | 是否获取充电信息（0/1） |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| View | obj | 视频基本信息（同上） |
| Card | obj | UP 主卡片（含粉丝数、关注状态） |
| Tags | array | 视频标签列表 |
| Reply | obj | 热门评论 |
| Related | array | 推荐视频列表 |

---

## 视频操作

### 点赞

> `https://api.bilibili.com/x/web-interface/archive/like`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| aid / bvid | num/str | 必要 | 视频 ID |
| like | num | 必要 | 1=点赞 2=取消 |
| csrf | str | 必要 | bili_jct 值 |

### 投币

> `https://api.bilibili.com/x/web-interface/coin/add`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| aid / bvid | num/str | 必要 | 视频 ID |
| multiply | num | 必要 | 投币数（1 或 2） |
| select_like | num | 非必要 | 同时点赞（0/1） |
| csrf | str | 必要 | bili_jct 值 |

### 收藏

> `https://api.bilibili.com/x/v3/fav/resource/deal`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| rid | num | 必要 | 视频 avid |
| type | num | 必要 | 2=视频 |
| add_media_ids | str | 非必要 | 添加到的收藏夹 mlid，逗号分隔 |
| del_media_ids | str | 非必要 | 从中移除的收藏夹 mlid，逗号分隔 |
| csrf | str | 必要 | bili_jct 值 |

---

## 获取视频播放地址

> `https://api.bilibili.com/x/player/playurl`

*请求方式：GET*
*认证：Cookie（SESSDATA）— 高清需要登录和大会员*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| avid / bvid | num/str | 必要 | 视频 ID |
| cid | num | 必要 | 分P的 cid（从视频信息接口获取） |
| qn | num | 非必要 | 画质（16=360P, 32=480P, 64=720P, 80=1080P, 112=1080P+, 116=1080P60, 120=4K, 126=杜比, 127=8K） |
| fnval | num | 非必要 | 流格式（1=mp4, 16=dash, 64=需要4K, 128=需要杜比, 256=需要8K, 512=需要av1） |
| fourk | num | 非必要 | 是否允许4K（0/1） |

**典型用法（DASH 格式）：**
```python
resp = requests.get(
    "https://api.bilibili.com/x/player/playurl",
    params={
        "bvid": "BV1xx411c7mD",
        "cid": 12345678,
        "fnval": 16,  # DASH 格式
        "fourk": 1,
    },
    headers=HEADERS,
    cookies={"SESSDATA": sessdata},
)
data = resp.json()["data"]
# data["dash"]["video"] — 视频流列表
# data["dash"]["audio"] — 音频流列表
```
