# gRPC + Protobuf 接口

## 目录
1. [gRPC 概述](#grpc-概述)
2. [连接配置](#连接配置)
3. [认证与元数据](#认证与元数据)
4. [常用 gRPC 接口](#常用-grpc-接口)
5. [Protobuf 定义来源](#protobuf-定义来源)

---

## gRPC 概述

B 站 APP 端使用 gRPC 协议访问部分高性能接口。相比 REST API，gRPC 接口通常返回更完整的数据，且部分功能只有 gRPC 版本。

gRPC 接口使用 Protobuf 编码，需要对应的 `.proto` 定义文件来编解码请求和响应。

---

## 连接配置

**gRPC 服务器：**
- `grpc.biliapi.net:443`（主要）
- `app.bilibili.com:443`（备用）

**协议：** HTTP/2 + TLS

**Python 连接示例：**
```python
import grpc

# 创建安全通道
channel = grpc.secure_channel(
    "grpc.biliapi.net:443",
    grpc.ssl_channel_credentials(),
)
```

---

## 认证与元数据

gRPC 请求通过 metadata（类似 HTTP headers）传递认证和设备信息。

### 必要的 Metadata

| Key | 说明 | 示例值 |
|-----|------|--------|
| `authorization` | 认证令牌 | `identify_v1 {access_key}` |
| `x-bili-device-bin` | 设备信息（Protobuf 编码） | 二进制 |
| `x-bili-metadata-bin` | 元数据（Protobuf 编码） | 二进制 |
| `x-bili-fawkes-req-bin` | Fawkes 信息（Protobuf 编码） | 二进制 |
| `user-agent` | 客户端标识 | `Bilibili/7.xx.x ...` |

### access_key 获取

`access_key` 是 APP 端的登录凭证，可通过以下方式获取：
1. APP 端 QR 码登录
2. APP 端密码登录
3. APP 端短信登录

登录后从响应中提取 `data.token_info.access_token`。

### Metadata Protobuf 结构

```protobuf
// x-bili-metadata-bin
message Metadata {
    string access_key = 1;    // APP 登录 token
    string mobi_app = 2;      // "android" / "iphone"
    string device = 3;        // "phone" / "pad"
    int32 build = 4;          // APP 版本号（如 7390300）
    string channel = 5;       // 渠道（如 "master"）
    string buvid = 6;         // 设备 buvid
    string platform = 7;      // "android" / "ios"
}

// x-bili-device-bin
message Device {
    int32 app_id = 1;         // APP ID（如 1）
    int32 build = 2;          // 版本号
    string buvid = 3;         // 设备 buvid
    string mobi_app = 4;      // "android"
    string platform = 5;      // "android"
    string device = 6;        // "phone"
    string channel = 7;       // "master"
    string brand = 8;         // 品牌
    string model = 9;         // 型号
    string osver = 10;        // 系统版本
}
```

---

## 常用 gRPC 接口

### 视频详情

**Service:** `bilibili.app.view.v1.View`
**Method:** `View`

```protobuf
// 请求
message ViewReq {
    int64 aid = 1;      // AV 号
    string bvid = 2;    // BV 号
    string from = 3;    // 来源
    string spmid = 4;   // SPM ID
}

// 响应包含完整的视频信息、UP主信息、推荐视频等
```

### 视频播放地址

**Service:** `bilibili.app.playurl.v1.PlayURL`
**Method:** `PlayView`

```protobuf
message PlayViewReq {
    int64 aid = 1;
    int64 cid = 2;
    int64 qn = 3;       // 画质
    int32 fnver = 4;     // 流版本
    int32 fnval = 5;     // 流格式
    int32 fourk = 6;     // 4K 标记
}
```

### 动态列表

**Service:** `bilibili.app.dynamic.v2.Dynamic`
**Method:** `DynAll` / `DynVideo`

### 搜索

**Service:** `bilibili.app.search.v1.Search`

### 弹幕

**Service:** `bilibili.community.service.dm.v1.DM`
**Method:** `DmSegMobile`（获取弹幕段）/ `DmView`（弹幕元信息）

---

## Protobuf 定义来源

完整的 `.proto` 定义文件在仓库的 `grpc_api/` 目录下：

```
grpc_api/
├── bilibili/
│   ├── app/
│   │   ├── view/v1/       # 视频详情
│   │   ├── playurl/v1/    # 播放地址
│   │   ├── search/v1/     # 搜索
│   │   ├── dynamic/v2/    # 动态
│   │   └── ...
│   ├── community/
│   │   └── service/dm/v1/ # 弹幕
│   ├── live/              # 直播
│   ├── metadata/          # 元数据定义
│   └── ...
├── datacenter/            # 数据中心
└── pgc/                   # 番剧
```

### 编译 Proto 文件

```bash
# 安装 protobuf 编译器和 Python 插件
pip install grpcio grpcio-tools

# 编译指定的 proto 文件
python -m grpc_tools.protoc \
  -I./grpc_api \
  --python_out=./generated \
  --grpc_python_out=./generated \
  grpc_api/bilibili/app/view/v1/view.proto
```

### Python gRPC 调用示例

```python
import grpc
# 假设已编译 proto 文件到 generated/
from generated.bilibili.app.view.v1 import view_pb2, view_pb2_grpc
from generated.bilibili.metadata import metadata_pb2

# 构建 metadata
meta = metadata_pb2.Metadata()
meta.access_key = "your_access_key"
meta.mobi_app = "android"
meta.build = 7390300
meta.platform = "android"

# 连接
channel = grpc.secure_channel(
    "grpc.biliapi.net:443",
    grpc.ssl_channel_credentials(),
)
stub = view_pb2_grpc.ViewStub(channel)

# 请求视频详情
req = view_pb2.ViewReq(aid=12345)
resp = stub.View(
    req,
    metadata=[
        ("authorization", f"identify_v1 {access_key}"),
        ("x-bili-metadata-bin", meta.SerializeToString()),
        ("user-agent", "Bilibili/7.39.0 (com.bilibili.app.in; build:7390300)"),
    ],
)
print(resp)
```
