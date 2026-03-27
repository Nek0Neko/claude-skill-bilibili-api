---
name: bilibili-api
description: B 站（Bilibili）野生 API 查询与调用指南。覆盖视频、用户、评论、动态、搜索、收藏、专栏、弹幕、消息等主站业务接口，包含 wbi 签名、Cookie/CSRF 鉴权、APP 签名、gRPC+Protobuf 调用、抓包分析等完整说明。当用户提到 B 站接口、bilibili API、B 站抓包、B 站签名、B 站接口调用、获取 B 站数据、监控 B 站用户/视频/动态、BV号/AV号转换时，务必使用此技能。即使用户没有明确提到"API"，只要涉及从 B 站获取数据、与 B 站服务端交互的编程任务（如爬取评论、下载视频信息、监控动态），也应触发此技能。
---

# Bilibili 野生 API 参考指南

本技能是 B 站非官方（野生）API 的完整参考，数据来源为社区逆向工程项目 [bilibili-api-collect-new](https://github.com/ILoveScratch2/bilibili-api-collect-new)。覆盖主站业务接口，不含官方开放平台和直播开放平台接口。

## 工作流程

当用户咨询 B 站 API 相关问题时，按以下步骤处理：

1. **识别需求** — 用户想查询什么数据？需要哪些接口？
2. **查阅 reference** — 根据业务领域读取对应的参考文件（见下方索引）
3. **确定鉴权方式** — 该接口需要哪种认证？Cookie/Wbi/APP？
4. **组装请求** — 给出完整的 Python 代码或 curl 命令
5. **解释响应** — 说明返回字段含义，帮助用户提取所需数据

## 标准响应格式

所有 REST API 返回统一 JSON 信封：

```json
{
  "code": 0,
  "message": "0",
  "ttl": 1,
  "data": { ... }
}
```

`code: 0` 表示成功，其他值为错误码。常见错误码：

| code | 含义 |
|------|------|
| -1 | 应用程序不存在或已被封禁 |
| -101 | 账号未登录 |
| -111 | CSRF 校验失败 |
| -352 | 风控校验失败（UA 或 wbi 参数异常） |
| -400 | 请求错误 |
| -403 | 权限不足 |
| -404 | 未找到 |
| -412 | 请求被拦截（IP 被风控） |
| -509 | 超出限制 |
| -799 | 请求过于频繁 |

## 鉴权方式速查

B 站接口有三种主要鉴权方式，根据接口类型选择：

### 1. Cookie 鉴权（Web 端主流）
- 请求头携带 `Cookie: SESSDATA=xxx`
- 写操作需附带 `csrf` 参数（值等于 `bili_jct` cookie）
- 大部分读接口无需登录，写接口必须登录
- 详见 `references/auth.md` "Cookie 鉴权"一节

### 2. Wbi 签名（2023年3月起 Web 端新增）
- 在查询参数中添加 `w_rid`（MD5 签名）和 `wts`（时间戳）
- 用于 `/x/space/wbi/acc/info`、`/x/v2/reply/wbi/main` 等带 `wbi` 路径的接口
- 密钥每日刷新，需从 nav 接口获取
- 详见 `references/auth.md` "Wbi 签名"一节（含完整 Python 实现）

### 3. APP 签名（移动端/TV 端）
- 使用 `appkey` + `appsec` 对参数计算 MD5 签名
- 添加 `appkey` 和 `sign` 参数
- 详见 `references/auth.md` "APP 签名"一节

## BV/AV 号转换

B 站视频有两种 ID：`aid`（AV 号，数字）和 `bvid`（BV 号，Base58 编码）。大部分接口同时支持两种 ID。

转换算法常量：
- `XOR_CODE = 23442827791579`
- `MASK_CODE = 2251799813685247`（2^51 - 1）
- `BASE = 58`
- 字母表：`FcwAPNKTMug3GV5Lj7EJnHpWsx4tb8haYeviqBz6rkCy12mUSDQX9RdoZf`

```python
XOR_CODE = 23442827791579
MASK_CODE = 2251799813685247
MAX_AID = 1 << 51
ALPHABET = "FcwAPNKTMug3GV5Lj7EJnHpWsx4tb8haYeviqBz6rkCy12mUSDQX9RdoZf"

def bv_to_av(bvid: str) -> int:
    bvid = list(bvid)
    bvid[3], bvid[9] = bvid[9], bvid[3]
    bvid[4], bvid[7] = bvid[7], bvid[4]
    tmp = 0
    for char in bvid[3:]:
        tmp = tmp * 58 + ALPHABET.index(char)
    return (tmp & MASK_CODE) ^ XOR_CODE

def av_to_bv(aid: int) -> str:
    bv = list("BV1000000000")
    bv_idx = len(bv) - 1
    tmp = (MAX_AID | aid) ^ XOR_CODE
    while tmp > 0:
        bv[bv_idx] = ALPHABET[tmp % 58]
        tmp //= 58
        bv_idx -= 1
    bv[3], bv[9] = bv[9], bv[3]
    bv[4], bv[7] = bv[7], bv[4]
    return "".join(bv)
```

## 评论区类型码（type）

评论接口的 `type` 参数指定评论区所属对象类型，`oid` 为对应对象 ID：

| type | 对象类型 | oid 含义 |
|------|----------|----------|
| 1 | 视频 | avid |
| 2 | 话题 | 话题 id |
| 4 | 活动 | 活动 id |
| 5 | 小视频 | 小视频 id |
| 6 | 小黑屋 | 仲裁 id |
| 7 | 公告 | 公告 id |
| 8 | 直播 | 直播间 id |
| 11 | 相簿 | 相簿 id |
| 12 | 专栏 | 专栏 cvid |
| 14 | 音频 | 音频 auid |
| 15 | 风纪委员会 | 众裁 id |
| 17 | 动态 | 动态 id |
| 22 | 漫画 | 漫画 mcid |
| 33 | 课程 | 课程 epid |

## 通用请求模板

### Python

```python
import requests

HEADERS = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Referer": "https://www.bilibili.com/",
}

def bilibili_get(url, params=None, sessdata=None):
    """通用 B 站 GET 请求"""
    cookies = {"SESSDATA": sessdata} if sessdata else {}
    resp = requests.get(url, params=params, headers=HEADERS, cookies=cookies)
    resp.raise_for_status()
    data = resp.json()
    if data["code"] != 0:
        raise Exception(f"API error {data['code']}: {data['message']}")
    return data["data"]
```

### curl

```bash
curl -G 'https://api.bilibili.com/x/web-interface/view' \
  -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)' \
  -H 'Referer: https://www.bilibili.com/' \
  --data-urlencode 'bvid=BV1xx411c7mD'
```

## Reference 文件索引

根据用户需求，读取对应的参考文件获取详细接口信息：

| 文件 | 内容 | 何时读取 |
|------|------|----------|
| `references/auth.md` | Wbi 签名（含完整算法和 Python 实现）、Cookie/CSRF、APP 签名、bili_ticket、v_voucher 反爬 | 涉及签名、鉴权、登录态、反爬时 |
| `references/video.md` | 视频信息、视频详情、分P、播放地址、视频操作（点赞/投币/收藏） | 涉及视频数据获取或操作时 |
| `references/user.md` | 用户信息、用户卡片、投稿列表、关注/粉丝、批量查询 | 涉及用户数据或监控用户时 |
| `references/comment.md` | 评论列表（分页/游标）、楼中楼、评论对话、评论操作 | 涉及评论获取或操作时 |
| `references/dynamic.md` | 动态列表、空间动态、动态详情、动态类型枚举 | 涉及动态获取或监控时 |
| `references/search.md` | 综合搜索、分类搜索、热搜、搜索建议 | 涉及搜索时 |
| `references/danmaku.md` | 弹幕获取（XML/Protobuf）、弹幕发送、历史弹幕 | 涉及弹幕时 |
| `references/misc.md` | 收藏夹、专栏、消息、番剧、音频、VIP 等 | 涉及其他业务时 |
| `references/grpc.md` | gRPC 连接、Protobuf 定义、APP 端高级接口 | 涉及 gRPC/Protobuf 时 |

## 常见任务速查

| 用户需求 | 需要的接口 | 参考文件 |
|----------|-----------|----------|
| 获取视频信息 | `/x/web-interface/view` | video.md |
| 获取用户信息 | `/x/space/wbi/acc/info` (需 Wbi) | user.md + auth.md |
| 获取评论 | `/x/v2/reply` 或 `/x/v2/reply/wbi/main` | comment.md |
| 获取用户动态 | `/x/polymer/web-dynamic/v1/feed/space` | dynamic.md |
| 获取用户投稿 | `/x/space/wbi/arc/search` (需 Wbi) | user.md + auth.md |
| 搜索视频/用户 | `/x/web-interface/wbi/search/type` (需 Wbi) | search.md + auth.md |
| 获取收藏夹 | `/x/v3/fav/folder/created/list-all` | misc.md |
| 获取弹幕 | `/x/v1/dm/list.so` (Protobuf) | danmaku.md |
| 监控用户全部动态+视频 | space 动态 + 投稿列表轮询 | dynamic.md + user.md + auth.md |

## 抓包分析指引

当用户提供抓包数据时：

1. **识别域名** — `api.bilibili.com`（主站 REST）、`app.bilibili.com`（APP REST/gRPC）、`api.vc.bilibili.com`（IM/动态旧版）、`api.live.bilibili.com`（直播）
2. **识别路径** — 路径中的关键词对应业务（`/x/v2/reply` = 评论、`/x/polymer/web-dynamic` = 动态）
3. **识别鉴权** — 有 `w_rid`+`wts` = Wbi、有 `appkey`+`sign` = APP、有 `csrf` = Cookie POST
4. **查阅 reference** — 根据路径找到对应文档，对照参数表解释每个字段
5. **说明响应结构** — 指出关键字段和嵌套结构

## 重要注意事项

- 所有接口为非官方逆向所得，可能随 B 站更新而变化
- 请求必须携带合理的 `User-Agent` 和 `Referer` 头，否则可能被风控
- Wbi 密钥每日更新，应做缓存+定时刷新
- 高频请求会触发 `-412` 或 `-352` 风控，需控制请求频率
- 涉及敏感信息（SESSDATA、bili_jct 等）时提醒用户注意安全
