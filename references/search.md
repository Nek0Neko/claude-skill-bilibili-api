# 搜索接口

## 目录
1. [综合搜索](#综合搜索)
2. [分类搜索](#分类搜索)
3. [搜索参数详解](#搜索参数详解)

---

## 综合搜索

> `https://api.bilibili.com/x/web-interface/wbi/search/all/v2`

*请求方式：GET*
*认证：Wbi 签名 + Cookie 中需包含 `buvid3`*

返回所有类型的搜索结果（视频、用户、番剧、直播等）。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| keyword | str | 必要 | 搜索关键词 |
| w_rid | str | 必要 | Wbi 签名 |
| wts | num | 必要 | 时间戳 |

**前置条件：** 需要先请求 `https://www.bilibili.com` 获取 `buvid3` 等 Cookie，否则返回 `-412`。

**错误码：** `0` 成功，`-400` 请求错误，`-412` 请求被拦截

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| numResults | num | 结果总数（最大 1000） |
| numPages | num | 总页数（最大 50） |
| page | num | 当前页（固定 1） |
| pagesize | num | 每页数量（固定 20） |
| top_tlist | obj | 各类型结果数量统计 |
| result | array | 按类型分组的结果列表 |
| show_module_list | array | 展示的类型列表 |

---

## 分类搜索

> `https://api.bilibili.com/x/web-interface/wbi/search/type`

*请求方式：GET*
*认证：Wbi 签名 + buvid3 Cookie + Referer（`.bilibili.com`域名）+ 合法 User-Agent*

按指定类型搜索。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| search_type | str | 必要 | 搜索类型（见下表） |
| keyword | str | 必要 | 搜索关键词 |
| order | str | 非必要 | 排序方式（因类型而异，见下） |
| order_sort | num | 非必要 | 排序方向（仅用户）：0=降序 1=升序 |
| user_type | num | 非必要 | 用户过滤：0=全部 1=UP主 2=普通 3=认证 |
| duration | num | 非必要 | 视频时长过滤：0=全部 1=<10分钟 2=10-30 3=30-60 4=>60 |
| tids | num | 非必要 | 视频分区过滤 |
| category_id | num | 非必要 | 专栏/相簿分类 |
| page | num | 非必要 | 页码，默认 1 |
| w_rid | str | 必要 | Wbi 签名 |
| wts | num | 必要 | 时间戳 |

**错误码：** `0` 成功，`-400` 请求错误，`-412` 被拦截，`-1200` 类型无效/被过滤

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| numResults | num | 结果总数（最大 1000） |
| numPages | num | 总页数（最大 50） |
| pagesize | num | 每页数量（20） |
| result | array | 搜索结果列表 |

---

## 搜索参数详解

### search_type 取值

| search_type | 含义 | 对应 result 内容 |
|-------------|------|-----------------|
| video | 视频 | 视频信息列表 |
| media_bangumi | 番剧 | 番剧信息 |
| media_ft | 影视 | 影视信息 |
| live | 直播 | 直播间/主播 |
| live_room | 直播间 | 直播间列表 |
| live_user | 主播 | 主播列表 |
| article | 专栏 | 专栏文章 |
| topic | 话题 | 话题列表 |
| bili_user | 用户 | 用户列表 |
| photo | 相簿 | 相簿列表 |

### order 排序方式

**视频搜索：**
| order | 含义 |
|-------|------|
| totalrank | 综合排序（默认） |
| click | 最多播放 |
| pubdate | 最新发布 |
| dm | 最多弹幕 |
| stow | 最多收藏 |
| scores | 最多评论 |

**用户搜索：**
| order | 含义 |
|-------|------|
| 0 | 默认排序 |
| fans | 粉丝数 |
| level | 等级 |

**直播搜索：**
| order | 含义 |
|-------|------|
| online | 人气（默认） |
| live_time | 最近开播 |

### Python 示例（搜索视频）

```python
from auth import enc_wbi, get_wbi_keys, HEADERS

img_key, sub_key = get_wbi_keys()

signed_params = enc_wbi(
    params={
        "search_type": "video",
        "keyword": "Python 教程",
        "order": "totalrank",
        "page": 1,
    },
    img_key=img_key,
    sub_key=sub_key,
)

resp = requests.get(
    "https://api.bilibili.com/x/web-interface/wbi/search/type",
    params=signed_params,
    headers=HEADERS,
    cookies={"buvid3": "your_buvid3"},
)
data = resp.json()["data"]
print(f"共 {data['numResults']} 条结果")
for item in data["result"]:
    print(f"  {item['title']} - 播放:{item.get('play', 'N/A')}")
```

### curl 示例

```bash
# 需要先获取 Wbi 签名参数
curl -G 'https://api.bilibili.com/x/web-interface/wbi/search/type' \
  -H 'User-Agent: Mozilla/5.0 ...' \
  -H 'Referer: https://www.bilibili.com/' \
  -H 'Cookie: buvid3=xxx' \
  --data-urlencode 'search_type=video' \
  --data-urlencode 'keyword=Python教程' \
  --data-urlencode 'w_rid=xxx' \
  --data-urlencode 'wts=xxx'
```
