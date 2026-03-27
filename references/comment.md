# 评论接口

## 目录
1. [获取评论列表（分页）](#获取评论列表分页)
2. [获取评论列表（游标，Wbi）](#获取评论列表游标)
3. [获取楼中楼回复](#获取楼中楼回复)
4. [获取评论对话](#获取评论对话)
5. [评论操作](#评论操作)
6. [评论对象结构](#评论对象结构)

所有评论接口的 `type` 和 `oid` 参数含义见 SKILL.md 中的"评论区类型码"表。

---

## 获取评论列表（分页）

> `https://api.bilibili.com/x/v2/reply`

*请求方式：GET*
*认证：Cookie（SESSDATA）或 APP access_key（可选，登录后可看到更多信息）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| sort | num | 非必要 | 排序：0=按时间（默认）1=按点赞 2=按回复数 |
| nohot | num | 非必要 | 0=显示热评（默认）1=隐藏热评 |
| ps | num | 非必要 | 每页数量，默认 20，范围 1-20 |
| pn | num | 非必要 | 页码，默认 1 |

**错误码：** `0` 成功，`-400` 请求错误，`-404` 未找到，`12002` 评论区已关闭，`12009` 类型无效

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| page.count | num | 评论总数 |
| page.num | num | 当前页 |
| page.size | num | 每页数量 |
| replies | array | 评论列表 |
| hots | array | 热门评论 |
| upper.top | obj | UP 主置顶评论 |

**Python 示例（获取视频全部评论）：**
```python
def get_all_comments(oid: int, type_: int = 1) -> list:
    """获取全部评论，type_=1 为视频评论"""
    all_comments = []
    pn = 1
    while True:
        resp = requests.get(
            "https://api.bilibili.com/x/v2/reply",
            params={"type": type_, "oid": oid, "pn": pn, "ps": 20, "sort": 1},
            headers=HEADERS,
        )
        data = resp.json()["data"]
        if not data["replies"]:
            break
        all_comments.extend(data["replies"])
        if pn * 20 >= data["page"]["count"]:
            break
        pn += 1
        time.sleep(0.5)
    return all_comments

# 获取视频 av12345 的全部评论
comments = get_all_comments(oid=12345, type_=1)
for c in comments:
    print(f"{c['member']['uname']}: {c['content']['message']}")
```

**curl：**
```bash
curl -G 'https://api.bilibili.com/x/v2/reply' \
  --data-urlencode 'type=1' \
  --data-urlencode 'oid=12345' \
  --data-urlencode 'sort=1' \
  --data-urlencode 'pn=1'
```

---

## 获取评论列表（游标）

> `https://api.bilibili.com/x/v2/reply/wbi/main`

*请求方式：GET*
*认证：Wbi 签名（w_rid + wts）*

新版评论接口，使用游标分页，支持更丰富的排序。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| mode | num | 非必要 | 排序：0/3=仅热门（默认）1=热门+时间 2=仅按时间 |
| pagination_str | str | 非必要 | 分页参数（JSON 字符串，见下） |
| plat | num | 非必要 | 平台类型 |
| seek_rpid | str | 非必要 | 首页传空字符串 |
| web_location | str | 非必要 | 默认 `"1315875"` |
| w_rid | str | 必要 | Wbi 签名 |
| wts | num | 必要 | 时间戳 |

**`pagination_str` 格式：**

首页：`{"offset":""}`

翻页：从上一次响应的 `data.cursor.pagination_reply` 获取，格式类似：
```json
{"offset":"{\"type\":1,\"direction\":1,\"data\":{\"pn\":2}}"}
```

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| cursor.all_count | num | 评论总数 |
| cursor.is_end | bool | 是否最后一页 |
| cursor.pagination_reply | obj | 下一页分页参数 |
| replies | array | 评论列表 |
| top_replies | array | 置顶评论 |

---

## 获取楼中楼回复

> `https://api.bilibili.com/x/v2/reply/reply`

*请求方式：GET*
*认证：Cookie 或 APP（可选）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| root | num | 必要 | 根评论 rpid |
| ps | num | 非必要 | 每页数量，默认 20，范围 1-20 |
| pn | num | 非必要 | 页码，默认 1 |

**响应 `data` 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| page.count | num | 楼中楼回复总数 |
| replies | array | 回复列表（最多 20 条） |
| root | obj | 根评论完整对象 |

**Python 示例：**
```python
def get_sub_replies(oid: int, root_rpid: int, type_: int = 1) -> list:
    """获取某条评论的全部楼中楼回复"""
    all_replies = []
    pn = 1
    while True:
        resp = requests.get(
            "https://api.bilibili.com/x/v2/reply/reply",
            params={"type": type_, "oid": oid, "root": root_rpid, "pn": pn, "ps": 20},
            headers=HEADERS,
        )
        data = resp.json()["data"]
        if not data["replies"]:
            break
        all_replies.extend(data["replies"])
        if pn * 20 >= data["page"]["count"]:
            break
        pn += 1
        time.sleep(0.3)
    return all_replies
```

---

## 获取评论对话

> `https://api.bilibili.com/x/v2/reply/dialog/cursor`

*请求方式：GET*

获取楼中楼内两人之间的对话线程。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| root | num | 必要 | 根评论 rpid |
| dialog | num | 必要 | 对话树根 rpid |
| size | num | 必要 | 每页数量 |
| min_floor | num | 非必要 | 最小楼层号 |

---

## 评论操作

### 发送评论

> `https://api.bilibili.com/x/v2/reply/add`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| root | num | 非必要 | 根评论 rpid（回复楼中楼时） |
| parent | num | 非必要 | 被回复评论 rpid |
| message | str | 必要 | 评论内容 |
| csrf | str | 必要 | bili_jct 值 |

### 点赞评论

> `https://api.bilibili.com/x/v2/reply/action`

*请求方式：POST*
*认证：Cookie*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| rpid | num | 必要 | 评论 rpid |
| action | num | 必要 | 1=点赞 0=取消 |
| csrf | str | 必要 | bili_jct 值 |

### 删除评论

> `https://api.bilibili.com/x/v2/reply/del`

*请求方式：POST*
*认证：Cookie*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 评论区类型 |
| oid | num | 必要 | 评论区目标 ID |
| rpid | num | 必要 | 评论 rpid |
| csrf | str | 必要 | bili_jct 值 |

---

## 评论对象结构

每条评论（replies 数组中的元素）包含以下字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| rpid | num | 评论 ID |
| oid | num | 评论区目标 ID |
| type | num | 评论区类型 |
| mid | num | 评论者 UID |
| root | num | 根评论 rpid（0=根评论） |
| parent | num | 被回复评论 rpid |
| count | num | 楼中楼回复数 |
| rcount | num | 回复数（包含已删除） |
| state | num | 状态（0=正常, 17=系统隐藏） |
| ctime | num | 发布时间戳 |
| like | num | 点赞数 |
| action | num | 当前用户操作（0=无, 1=已赞, 2=已踩） |
| member | obj | 评论者信息 |
| member.mid | str | UID |
| member.uname | str | 昵称 |
| member.avatar | str | 头像 URL |
| member.vip | obj | 大会员信息 |
| content | obj | 评论内容 |
| content.message | str | 评论文本 |
| content.emote | obj | 表情数据 |
| content.pictures | array | 图片列表 |
| replies | array/null | 楼中楼预览（最多 3 条） |
| up_action | obj | UP 主互动（like/reply） |
| reply_control | obj | 时间显示、IP 属地等 |
