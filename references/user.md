# 用户接口

## 目录
1. [用户详细信息（Wbi）](#用户详细信息)
2. [用户名片信息](#用户名片信息)
3. [当前登录用户信息](#当前登录用户信息)
4. [批量获取用户信息](#批量获取用户信息)
5. [用户投稿列表（Wbi）](#用户投稿列表)
6. [用户投稿列表（APP 游标）](#用户投稿列表app-游标)
7. [用户置顶/代表作](#用户置顶代表作)
8. [用户投币/点赞历史](#用户投币点赞历史)

---

## 用户详细信息

> `https://api.bilibili.com/x/space/wbi/acc/info`

*请求方式：GET*
*认证：Cookie（SESSDATA）+ Wbi 签名（w_rid + wts）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| mid | num | 必要 | 目标用户 UID |
| w_rid | str | 必要 | Wbi 签名 |
| wts | num | 必要 | 当前时间戳 |

**错误码：** `-400` 请求错误，`-403` 权限不足，`-404` 用户不存在

**响应 `data` 主要字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| mid | num | UID |
| name | str | 昵称 |
| sex | str | 性别（男/女/保密） |
| face | str | 头像 URL |
| sign | str | 签名 |
| rank | num | 等级排名 |
| level | num | 用户等级（0-6） |
| coins | num | 硬币数（仅自己可见） |
| birthday | str | 生日 |
| vip | obj | 大会员信息 |
| vip.type | num | 0=无 1=月度 2=年度及以上 |
| vip.status | num | 0=无效 1=有效 |
| official | obj | 认证信息 |
| official.type | num | -1=无 0=UP主认证 1=机构认证 |
| official.title | str | 认证说明 |
| live_room | obj | 直播间信息 |
| live_room.roomid | num | 直播间 ID |
| live_room.liveStatus | num | 0=未开播 1=直播中 |
| school | obj | 学校信息 |
| profession | obj | 职业信息 |

**Python 示例：**
```python
from auth import enc_wbi, get_wbi_keys, HEADERS
import requests

img_key, sub_key = get_wbi_keys()
signed_params = enc_wbi(
    params={"mid": 53456},
    img_key=img_key,
    sub_key=sub_key,
)
resp = requests.get(
    "https://api.bilibili.com/x/space/wbi/acc/info",
    params=signed_params,
    headers=HEADERS,
)
user = resp.json()["data"]
print(f"{user['name']} (UID:{user['mid']}) Lv.{user['level']}")
```

---

## 用户名片信息

> `https://api.bilibili.com/x/web-interface/card`

*请求方式：GET*
*认证：无需（可选 Cookie）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| mid | num | 必要 | 目标用户 UID |
| photo | bool | 非必要 | 是否请求主页头图 |

**响应 `data` 主要字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| card | obj | 用户卡片 |
| card.mid | str | UID |
| card.name | str | 昵称 |
| card.face | str | 头像 |
| card.level_info | obj | 等级信息 |
| card.vip | obj | 大会员信息 |
| following | bool | 是否关注 |
| archive_count | num | 投稿数 |
| article_count | num | 专栏数 |
| follower | num | 粉丝数 |
| like_num | num | 获赞数 |

适合快速获取用户基本信息和粉丝数，无需 Wbi 签名。

---

## 当前登录用户信息

> `https://api.bilibili.com/x/space/myinfo`

*请求方式：GET*
*认证：Cookie（SESSDATA）必要*
*参数：无*

返回当前登录用户的完整信息（mid, name, coins, following, follower 等）。

---

## 批量获取用户信息

### PC/Electron 端（最多 50 人）

> `https://api.bilibili.com/x/polymer/pc-electron/v1/user/cards`

*请求方式：GET*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| uids | str | 必要 | 逗号分隔的 UID 列表，最多 50 个 |

响应 `data` 为对象，key 是 UID，value 包含 mid, face, name, official, vip。

### VC 端（最多 50 人）

> `https://api.vc.bilibili.com/account/v1/user/cards`

*请求方式：GET*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| uids | str | 必要 | 逗号分隔的 UID 列表 |

响应 `data` 为数组，包含 mid, name, face, sign, rank, level。

---

## 用户投稿列表

> `https://api.bilibili.com/x/space/wbi/arc/search`

*请求方式：GET*
*认证：Wbi 签名*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| mid | num | 必要 | 目标用户 UID |
| order | str | 非必要 | 排序：`pubdate`=最新（默认）, `click`=最多播放, `stow`=最多收藏 |
| tid | num | 非必要 | 分区过滤，0=全部 |
| keyword | str | 非必要 | 搜索关键词 |
| pn | num | 非必要 | 页码，默认 1 |
| ps | num | 非必要 | 每页数量，默认 30 |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| list.tlist | obj | 分区统计（key=tid, value={count, name, tid}） |
| list.vlist | array | 视频列表 |
| page.count | num | 总数 |
| page.pn | num | 当前页 |
| page.ps | num | 每页数量 |

**`list.vlist[]` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| aid | num | AV 号 |
| bvid | str | BV 号 |
| title | str | 标题 |
| pic | str | 封面 |
| description | str | 简介 |
| length | str | 时长（"MM:SS"格式） |
| created | num | 发布时间戳 |
| play | num | 播放量 |
| comment | num | 评论数 |
| video_review | num | 弹幕数 |
| favorites | num | 收藏数 |

**Python 示例（获取用户全部投稿）：**
```python
def get_all_videos(mid: int, img_key: str, sub_key: str) -> list:
    all_videos = []
    pn = 1
    while True:
        signed = enc_wbi(
            params={"mid": mid, "pn": pn, "ps": 30, "order": "pubdate"},
            img_key=img_key,
            sub_key=sub_key,
        )
        resp = requests.get(
            "https://api.bilibili.com/x/space/wbi/arc/search",
            params=signed, headers=HEADERS,
        )
        data = resp.json()["data"]
        vlist = data["list"]["vlist"]
        if not vlist:
            break
        all_videos.extend(vlist)
        if len(all_videos) >= data["page"]["count"]:
            break
        pn += 1
        time.sleep(0.5)  # 控制频率
    return all_videos
```

---

## 用户投稿列表（APP 游标）

> `https://app.biliapi.com/x/v2/space/archive/cursor`

*请求方式：GET*
*认证：APP 签名（可选）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| vmid | num | 必要 | 目标用户 UID |
| aid | num | 非必要 | 游标（上一页最后一个视频的 aid） |
| order | str | 非必要 | `pubdate`=最新, `click`=最多播放 |
| ps | num | 非必要 | 每页数量，默认 20 |

无需 Wbi 签名，适合简单场景。

---

## 用户置顶/代表作

### 查询置顶视频

> `https://api.bilibili.com/x/space/top/arc`

*请求方式：GET*
*参数：* `vmid`（必要，用户 UID）

### 查询代表作

> `https://api.bilibili.com/x/space/masterpiece`

*请求方式：GET*
*参数：* `vmid`（必要）
*返回：* 最多 3 个视频对象的数组

---

## 用户投币/点赞历史

### 投币历史

> `https://api.bilibili.com/x/space/coin/video`

*请求方式：GET*
*认证：Cookie（隐私设置为公开时无需）*
*参数：* `vmid`（必要）

### 点赞历史

> `https://api.bilibili.com/x/space/like/video`

*请求方式：GET*
*认证：Cookie（隐私设置为公开时无需）*
*参数：* `vmid`（必要）
