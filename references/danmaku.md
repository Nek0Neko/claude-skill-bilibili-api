# 弹幕接口

## 目录
1. [获取实时弹幕（Protobuf）](#获取实时弹幕protobuf)
2. [获取实时弹幕（XML，旧版）](#获取实时弹幕xml)
3. [获取历史弹幕](#获取历史弹幕)
4. [发送弹幕](#发送弹幕)
5. [弹幕属性说明](#弹幕属性说明)

---

## 获取实时弹幕（Protobuf）

> `https://api.bilibili.com/x/v1/dm/list.so`

*请求方式：GET*
*认证：无需*
*响应类型：Protobuf（`dm.v1.DmSegMobileReply`）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| oid | num | 必要 | 视频 cid |
| type | num | 非必要 | 1=视频弹幕（默认） |
| segment_index | num | 非必要 | 分段索引（每段 6 分钟，从 1 开始） |

**Python 示例：**
```python
import requests
from google.protobuf import descriptor_pb2

# 需要编译 dm.proto 文件，或使用 bilibili-api 库
# 简单方式：直接用 requests 获取二进制数据
resp = requests.get(
    "https://api.bilibili.com/x/v1/dm/list.so",
    params={"oid": 12345678, "type": 1, "segment_index": 1},
    headers=HEADERS,
)
# resp.content 为 Protobuf 二进制数据
# 需要用对应的 proto 定义解析
```

**使用 bilibili-api-python 库简化：**
```python
# pip install bilibili-api-python
from bilibili_api import video, sync

v = video.Video(bvid="BV1xx411c7mD")
danmakus = sync(v.get_danmakus(page_index=0))
for dm in danmakus:
    print(f"[{dm.send_time}] {dm.text}")
```

---

## 获取实时弹幕（XML）

> `https://api.bilibili.com/x/v1/dm/list.so` 或 `https://comment.bilibili.com/{cid}.xml`

*请求方式：GET*
*认证：无需*
*响应类型：XML*

旧版接口，返回 XML 格式弹幕，每条弹幕为 `<d>` 标签。

**`<d>` 标签 `p` 属性格式：** 逗号分隔的 8 个值：
`出现时间,模式,字号,颜色,发送时间,弹幕池,用户hash,弹幕ID`

```bash
curl 'https://comment.bilibili.com/12345678.xml' --compressed
```

**Python 解析示例：**
```python
import requests
import xml.etree.ElementTree as ET

resp = requests.get(
    f"https://comment.bilibili.com/{cid}.xml",
    headers=HEADERS,
)
resp.encoding = "utf-8"
root = ET.fromstring(resp.text)
for d in root.findall("d"):
    attrs = d.get("p").split(",")
    time_pos = float(attrs[0])  # 出现时间（秒）
    mode = int(attrs[1])        # 弹幕模式
    color = int(attrs[3])       # 颜色（十进制）
    text = d.text
    print(f"[{time_pos:.1f}s] {text}")
```

---

## 获取历史弹幕

> `https://api.bilibili.com/x/v2/dm/history`

*请求方式：GET*
*认证：Cookie（SESSDATA）必要*
*响应类型：XML*

获取某一天的历史弹幕。

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 1=视频弹幕 |
| oid | num | 必要 | 视频 cid |
| date | str | 必要 | 日期（`YYYY-MM-DD` 格式） |

```python
resp = requests.get(
    "https://api.bilibili.com/x/v2/dm/history",
    params={"type": 1, "oid": 12345678, "date": "2024-01-15"},
    headers=HEADERS,
    cookies={"SESSDATA": sessdata},
)
```

---

## 发送弹幕

> `https://api.bilibili.com/x/v2/dm/post`

*请求方式：POST*
*认证：Cookie（SESSDATA）*

| 参数 | 类型 | 必要 | 说明 |
|------|------|------|------|
| type | num | 必要 | 1=视频弹幕 |
| oid | num | 必要 | 视频 cid |
| msg | str | 必要 | 弹幕内容 |
| bvid | str | 必要 | 视频 BV 号 |
| progress | num | 必要 | 弹幕出现时间（毫秒） |
| color | num | 非必要 | 颜色（十进制，默认白色 16777215） |
| fontsize | num | 非必要 | 字号：18=小 25=标准（默认）36=大 |
| mode | num | 非必要 | 模式：1=滚动 4=底部 5=顶部 6=逆向 |
| pool | num | 非必要 | 弹幕池：0=普通 1=字幕 2=特殊 |
| csrf | str | 必要 | bili_jct 值 |

---

## 弹幕属性说明

### 弹幕模式（mode）

| 值 | 含义 |
|----|------|
| 1 | 滚动弹幕 |
| 4 | 底部弹幕 |
| 5 | 顶部弹幕 |
| 6 | 逆向滚动弹幕 |
| 7 | 高级弹幕 |
| 8 | 代码弹幕 |
| 9 | BAS 弹幕 |

### 弹幕池（pool）

| 值 | 含义 |
|----|------|
| 0 | 普通弹幕 |
| 1 | 字幕弹幕 |
| 2 | 特殊弹幕 |

### 常用颜色

| 颜色 | 十进制值 |
|------|---------|
| 白色 | 16777215 |
| 红色 | 16711680 |
| 绿色 | 65280 |
| 蓝色 | 255 |
| 黄色 | 16776960 |
| 粉色 | 16738740 |
| 紫色 | 6737050 |
