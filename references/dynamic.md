# 动态接口

## 目录
1. [获取动态列表（关注的人）](#获取动态列表)
2. [获取用户空间动态](#获取用户空间动态)
3. [获取动态详情](#获取动态详情)
4. [动态类型枚举](#动态类型枚举)
5. [动态内容结构](#动态内容结构)

---

## 获取动态列表

> `https://api.bilibili.com/x/polymer/web-dynamic/v1/feed/all`

*请求方式：GET*
*认证：Cookie（SESSDATA）必要*

获取当前登录用户关注的人的动态。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | str | 非必要 | 过滤：`"all"`（默认）、`"video"`、`"pgc"`、`"article"` |
| offset | str | 非必要 | 分页偏移（上一页 data.offset 的值） |
| update_baseline | str | 非必要 | 更新基线 |
| platform | str | 非必要 | `"web"` |
| features | str | 非必要 | `"itemOpusStyle,listOnlyfans,opusBigCover,onlyfansVote,decorationCard,onlyfansAssetsV2,forwardListHidden,ugcDelete"` |

**错误码：** `0` 成功，`-101` 未登录

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| has_more | bool | 是否还有更多 |
| items | array | 动态列表 |
| offset | str | 下一页偏移值（等于最后一条动态 ID） |
| update_baseline | str | 更新基线（等于第一条动态 ID） |
| update_num | num | 新动态数量 |

---

## 获取用户空间动态

> `https://api.bilibili.com/x/polymer/web-dynamic/v1/feed/space`

*请求方式：GET*
*认证：建议 Cookie 登录（未登录需 Wbi 签名 + buvid3 + dm_img 风控参数）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| host_mid | str | 必要 | 目标用户 UID |
| offset | str | 非必要 | 分页偏移（上一页 data.offset 的值） |
| timezone_offset | num | 非必要 | 时区偏移，默认 -480 |
| platform | str | 非必要 | `"web"` |
| features | str | 非必要 | 同上 |
| web_location | str | 非必要 | 默认 `"333.1387"` |

**未登录时额外需要的参数：**

| 参数 | 说明 |
|------|------|
| w_rid | Wbi 签名 |
| wts | 时间戳 |
| dm_img_list | 风控参数（数组） |
| dm_img_str | 风控参数 |
| dm_cover_img_str | 风控参数 |
| dm_img_inter | 风控参数 |

该接口反爬较严格，建议携带 Cookie 登录态访问。

**响应结构与 `/feed/all` 完全一致。**

**Python 示例（获取用户全部动态）：**
```python
def get_user_dynamics(host_mid: int, sessdata: str = None) -> list:
    """获取用户的全部动态"""
    all_dynamics = []
    offset = ""
    cookies = {"SESSDATA": sessdata} if sessdata else {}

    while True:
        params = {
            "host_mid": str(host_mid),
            "platform": "web",
            "features": "itemOpusStyle,listOnlyfans,opusBigCover,onlyfansVote,"
                        "decorationCard,onlyfansAssetsV2,forwardListHidden,ugcDelete",
        }
        if offset:
            params["offset"] = offset

        resp = requests.get(
            "https://api.bilibili.com/x/polymer/web-dynamic/v1/feed/space",
            params=params,
            headers=HEADERS,
            cookies=cookies,
        )
        data = resp.json()["data"]
        items = data.get("items", [])
        if not items:
            break
        all_dynamics.extend(items)

        if not data.get("has_more"):
            break
        offset = data["offset"]
        time.sleep(0.5)

    return all_dynamics

# 使用
dynamics = get_user_dynamics(host_mid=53456, sessdata="your_sessdata")
for d in dynamics:
    dtype = d["type"]
    author = d["modules"]["module_author"]["name"]
    pub_time = d["modules"]["module_author"]["pub_time"]
    print(f"[{pub_time}] {author} - {dtype}")
```

**curl：**
```bash
curl -G 'https://api.bilibili.com/x/polymer/web-dynamic/v1/feed/space' \
  -H 'Cookie: SESSDATA=xxx' \
  --data-urlencode 'host_mid=53456' \
  --data-urlencode 'platform=web'
```

---

## 获取动态详情

> `https://api.bilibili.com/x/polymer/web-dynamic/v1/detail`

*请求方式：GET*
*认证：Cookie（可选）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| id | str | 必要 | 动态 ID |
| timezone_offset | num | 非必要 | 时区偏移 |

**响应 `data.item`** 结构与动态列表中的单条动态一致。

---

## 动态类型枚举

| type 值 | 含义 | major 类型 |
|---------|------|-----------|
| DYNAMIC_TYPE_AV | 投稿视频 | MAJOR_TYPE_ARCHIVE |
| DYNAMIC_TYPE_DRAW | 带图动态 | MAJOR_TYPE_DRAW |
| DYNAMIC_TYPE_WORD | 纯文字动态 | 无 major |
| DYNAMIC_TYPE_ARTICLE | 专栏文章 | MAJOR_TYPE_ARTICLE |
| DYNAMIC_TYPE_FORWARD | 转发动态 | 继承原动态 |
| DYNAMIC_TYPE_MUSIC | 音频 | MAJOR_TYPE_MUSIC |
| DYNAMIC_TYPE_PGC | 番剧/影视 | MAJOR_TYPE_PGC |
| DYNAMIC_TYPE_LIVE_RCMD | 直播推荐 | MAJOR_TYPE_LIVE_RCMD |
| DYNAMIC_TYPE_UGC_SEASON | 合集更新 | MAJOR_TYPE_UGC_SEASON |
| DYNAMIC_TYPE_COMMON_SQUARE | 通用卡片 | MAJOR_TYPE_COMMON |
| DYNAMIC_TYPE_COURSES_SEASON | 课程更新 | MAJOR_TYPE_COURSES |
| DYNAMIC_TYPE_LIVE | 直播 | MAJOR_TYPE_LIVE |

---

## 动态内容结构

每条动态 item 包含以下关键模块：

### `modules.module_author` — 发布者信息

| 字段 | 类型 | 说明 |
|------|------|------|
| mid | num | 发布者 UID |
| name | str | 昵称 |
| face | str | 头像 |
| pub_time | str | 发布时间（文字） |
| pub_ts | num | 发布时间戳 |
| pub_action | str | 发布动作描述（如"投稿了视频"） |
| vip | obj | 大会员信息 |
| official_verify | obj | 认证信息 |

### `modules.module_dynamic` — 动态内容

**`desc`** — 文本内容（可能为 null）：

| 字段 | 类型 | 说明 |
|------|------|------|
| text | str | 纯文本 |
| rich_text_nodes | array | 富文本节点列表 |

富文本节点类型：
- `RICH_TEXT_NODE_TYPE_TEXT` — 普通文本
- `RICH_TEXT_NODE_TYPE_AT` — @提及（含 `rid` 即被@用户的 UID）
- `RICH_TEXT_NODE_TYPE_EMOJI` — 表情（含 `emoji.icon_url`）
- `RICH_TEXT_NODE_TYPE_TOPIC` — 话题
- `RICH_TEXT_NODE_TYPE_WEB` — 链接

**`major`** — 主要内容，根据类型不同：

**MAJOR_TYPE_ARCHIVE（视频）：**

| 字段 | 说明 |
|------|------|
| major.archive.aid | AV 号 |
| major.archive.bvid | BV 号 |
| major.archive.title | 标题 |
| major.archive.cover | 封面 |
| major.archive.desc | 简介 |
| major.archive.duration_text | 时长文本 |
| major.archive.stat.play | 播放量 |
| major.archive.stat.danmaku | 弹幕数 |

**MAJOR_TYPE_DRAW（图片）：**

| 字段 | 说明 |
|------|------|
| major.draw.id | 相簿 ID |
| major.draw.items | 图片数组 |
| major.draw.items[].src | 图片 URL |
| major.draw.items[].width | 宽度 |
| major.draw.items[].height | 高度 |

**MAJOR_TYPE_ARTICLE（专栏）：**

| 字段 | 说明 |
|------|------|
| major.article.id | 专栏 cvid |
| major.article.title | 标题 |
| major.article.desc | 摘要 |
| major.article.covers | 封面数组 |

### `modules.module_stat` — 互动数据

| 字段 | 说明 |
|------|------|
| like.count | 点赞数 |
| comment.count | 评论数 |
| forward.count | 转发数 |

### `basic` — 评论区关联

| 字段 | 说明 |
|------|------|
| comment_id_str | 评论区 oid |
| comment_type | 评论区类型（对应评论接口的 type） |
| rid_str | 关联资源 ID |

### 转发动态的 `orig` 字段

当 `type` 为 `DYNAMIC_TYPE_FORWARD` 时，`orig` 包含被转发的原始动态，结构与普通动态 item 一致。

### `modules.module_tag`

置顶动态有 `text: "置顶"` 标记。
