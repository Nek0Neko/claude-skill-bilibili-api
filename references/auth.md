# 鉴权与签名

## 目录
1. [Wbi 签名](#wbi-签名)
2. [Cookie / CSRF 鉴权](#cookie--csrf-鉴权)
3. [APP 签名](#app-签名)
4. [bili_ticket](#bili_ticket)
5. [v_voucher 反爬验证](#v_voucher-反爬验证)
6. [常用请求头](#常用请求头)

---

## Wbi 签名

自 2023 年 3 月起，B 站 Web 端部分 API 要求 Wbi 签名。未正确签名的请求会返回 `v_voucher` 而非真实数据。

### 算法步骤

**第 1 步：获取密钥**

从 nav 接口获取 `img_key` 和 `sub_key`：

> `https://api.bilibili.com/x/web-interface/nav`

响应中提取：
- `data.wbi_img.img_url` → 取 URL 末尾文件名（去掉 `.png`）得到 `img_key`（32 位 hex）
- `data.wbi_img.sub_url` → 同理得到 `sub_key`（32 位 hex）

密钥全站统一，**每日刷新**，应缓存使用。

**第 2 步：生成 mixin_key**

将 `img_key + sub_key` 拼接为 64 字符字符串，按以下查找表重新排列，取前 32 字符：

```python
MIXIN_KEY_ENC_TAB = [
    46, 47, 18, 2, 53, 8, 23, 32, 15, 50, 10, 31, 58, 3, 45, 35,
    27, 43, 5, 49, 33, 9, 42, 19, 29, 28, 14, 39, 12, 38, 41, 13,
    37, 48, 7, 16, 24, 55, 40, 61, 26, 17, 0, 1, 60, 51, 30, 4,
    22, 25, 54, 21, 56, 59, 6, 63, 57, 62, 11, 36, 20, 34, 44, 52
]
```

**第 3 步：计算 w_rid**

1. 添加参数 `wts` = 当前 Unix 时间戳（秒）
2. 按 key 字母序排列所有参数
3. 从所有参数**值**中过滤掉字符 `!'()*`
4. URL 编码为查询字符串（空格用 `%20`，大写 hex 如 `%2F`）
5. 在末尾拼接 `mixin_key`
6. 计算 MD5 哈希，即为 `w_rid`

**第 4 步：附加参数**

将 `w_rid` 和 `wts` 加入请求的查询参数中。

### 完整 Python 实现

```python
from functools import reduce
from hashlib import md5
import urllib.parse
import time
import requests

MIXIN_KEY_ENC_TAB = [
    46, 47, 18, 2, 53, 8, 23, 32, 15, 50, 10, 31, 58, 3, 45, 35,
    27, 43, 5, 49, 33, 9, 42, 19, 29, 28, 14, 39, 12, 38, 41, 13,
    37, 48, 7, 16, 24, 55, 40, 61, 26, 17, 0, 1, 60, 51, 30, 4,
    22, 25, 54, 21, 56, 59, 6, 63, 57, 62, 11, 36, 20, 34, 44, 52
]

HEADERS = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
                  "(KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Referer": "https://www.bilibili.com/",
}

def get_mixin_key(orig: str) -> str:
    return reduce(lambda s, i: s + orig[i], MIXIN_KEY_ENC_TAB, "")[:32]

def enc_wbi(params: dict, img_key: str, sub_key: str) -> dict:
    mixin_key = get_mixin_key(img_key + sub_key)
    curr_time = round(time.time())
    params["wts"] = curr_time
    params = dict(sorted(params.items()))
    params = {
        k: "".join(filter(lambda c: c not in "!'()*", str(v)))
        for k, v in params.items()
    }
    query = urllib.parse.urlencode(params)
    wbi_sign = md5((query + mixin_key).encode()).hexdigest()
    params["w_rid"] = wbi_sign
    return params

def get_wbi_keys() -> tuple[str, str]:
    resp = requests.get(
        "https://api.bilibili.com/x/web-interface/nav",
        headers=HEADERS,
    )
    resp.raise_for_status()
    json_content = resp.json()
    img_url: str = json_content["data"]["wbi_img"]["img_url"]
    sub_url: str = json_content["data"]["wbi_img"]["sub_url"]
    img_key = img_url.rsplit("/", 1)[1].split(".")[0]
    sub_key = sub_url.rsplit("/", 1)[1].split(".")[0]
    return img_key, sub_key

# 使用示例
img_key, sub_key = get_wbi_keys()
signed_params = enc_wbi(
    params={"mid": 12345, "platform": "web"},
    img_key=img_key,
    sub_key=sub_key,
)
query = urllib.parse.urlencode(signed_params)
# 拼接到 URL: https://api.bilibili.com/x/space/wbi/acc/info?{query}
```

---

## Cookie / CSRF 鉴权

### Cookie 字段

| Cookie | 含义 | 用途 |
|--------|------|------|
| `SESSDATA` | 登录凭证 | 所有需要登录的接口 |
| `bili_jct` | CSRF Token | POST 请求的 `csrf` 参数值 |
| `DedeUserID` | 当前用户 UID | 部分接口需要 |
| `DedeUserID__ckMd5` | UID 校验 | 部分接口需要 |
| `buvid3` | 设备标识 | 搜索等接口的风控校验 |
| `sid` | Session ID | Cookie 刷新时需要 |

### 使用方式

**GET 请求（读操作）：**
```python
cookies = {"SESSDATA": "your_sessdata_here"}
resp = requests.get(url, params=params, headers=HEADERS, cookies=cookies)
```

**POST 请求（写操作）：**
```python
cookies = {"SESSDATA": "your_sessdata", "bili_jct": "your_bili_jct"}
data = {
    "oid": 12345,
    "type": 1,
    "csrf": cookies["bili_jct"],  # csrf 值等于 bili_jct
}
resp = requests.post(url, data=data, headers=HEADERS, cookies=cookies)
```

### curl 示例
```bash
# GET（携带 Cookie）
curl 'https://api.bilibili.com/x/space/myinfo' \
  -H 'Cookie: SESSDATA=your_sessdata'

# POST（携带 CSRF）
curl 'https://api.bilibili.com/x/relation/modify' \
  -H 'Cookie: SESSDATA=xxx; bili_jct=yyy' \
  -d 'fid=12345&act=1&re_src=11&csrf=yyy'
```

### Cookie 获取方式

1. 浏览器登录 bilibili.com
2. F12 → Application → Cookies → `.bilibili.com`
3. 复制 `SESSDATA`、`bili_jct` 等值

### Cookie 有效期与刷新

- SESSDATA 有效期约 6 个月
- 可通过 Cookie 刷新接口延续有效期
- 刷新流程：检查状态 → RSA 加密 → 获取凭证 → 刷新 Cookie → 确认 + SSO
- 详见仓库 `docs/login/cookie_refresh.md`

---

## APP 签名

用于移动端/TV 端 REST API。

### 算法

1. 在参数中添加 `appkey` 字段
2. 按 key 字母序排列所有参数
3. URL 编码为查询字符串
4. 在末尾拼接 `appsec`（密钥，不传输）
5. 计算 MD5 哈希
6. 将哈希值作为 `sign` 参数加入请求

### Python 实现

```python
import hashlib
import urllib.parse

def app_sign(params: dict, appkey: str, appsec: str) -> dict:
    params["appkey"] = appkey
    params = dict(sorted(params.items()))
    query = urllib.parse.urlencode(params)
    sign = hashlib.md5((query + appsec).encode()).hexdigest()
    params["sign"] = sign
    return params

# 常用 appkey/appsec（Android 端）
APPKEY = "1d8b6e7d45233436"
APPSEC = "560c52ccd288fed045859ed18bffd973"

signed = app_sign({"id": 114514, "str": "1919810"}, APPKEY, APPSEC)
```

### 常用 AppKey/AppSec

| 平台 | appkey | appsec |
|------|--------|--------|
| Android | `1d8b6e7d45233436` | `560c52ccd288fed045859ed18bffd973` |
| iOS | `27eb53fc9058f8c3` | `c2ed53a74eebd01e2c920a89faa5e3de` |
| TV | `4409e2ce8ffd12b8` | `59b43e04ad6965f34319062b478f83dd` |

完整列表见仓库 `docs/misc/sign/APPKey.md`。

---

## bili_ticket

JWT 令牌，放在 Cookie 中，有效期 3 天。非必需，但可降低风控触发概率。

### 获取方式

```python
import hmac
import hashlib
import time
import requests

def get_bili_ticket():
    ts = int(time.time())
    hex_sign = hmac.new(
        b"XgwSnGZ1p", f"ts{ts}".encode(), hashlib.sha256
    ).hexdigest()
    resp = requests.post(
        "https://api.bilibili.com/bapis/bilibili.api.ticket.v1.Ticket/GenWebTicket",
        params={"key_id": "ec02", "hexsign": hex_sign, "context[ts]": ts, "csrf": ""},
    )
    return resp.json()["data"]["ticket"]
```

---

## v_voucher 反爬验证

当请求被风控拦截，返回 code `-352` 并附带 `v_voucher` 字段时，需进行验证：

1. 注册 voucher：`POST /x/gaia-vgate/v1/register` — 传入 `v_voucher` 值
2. 获取 GeeTest 验证参数（`gt`、`challenge`）
3. 完成 GeeTest 滑块/点选验证
4. 验证结果：`POST /x/gaia-vgate/v1/validate` — 传入验证结果
5. 获取 `gaia_vtoken`，将其加入原请求重试

---

## 常用请求头

所有请求建议携带以下头部，否则可能触发风控：

```python
HEADERS = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
                  "(KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Referer": "https://www.bilibili.com/",
    "Origin": "https://www.bilibili.com",
}
```
