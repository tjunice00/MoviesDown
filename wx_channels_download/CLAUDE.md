# Claude Code 项目说明

## 项目概述

微信视频号下载器 - 一个用于下载微信视频号视频的工具，支持批量下载、清晰度选择、按标题搜索视频等功能。

## 技术栈

- **后端**: Go (Gin 框架)
- **前端**: 原生 HTML/CSS/JavaScript（嵌入到 Go 二进制中）
- **通信**: WebSocket + REST API
- **代理**: 证书注入实现视频流拦截

## 项目结构

```
wx_channels_download/
├── main.go                 # 入口文件
├── internal/
│   ├── api/
│   │   ├── ui/index.html   # Web 管理界面（嵌入到 Go 服务）
│   │   ├── handler.go      # API 处理函数
│   │   ├── routes.go       # 路由配置
│   │   └── types/types.go  # API 类型定义
│   ├── channels/
│   │   └── client.go       # WebSocket 客户端，与微信前端通信
│   └── interceptor/
│       └── inject/src/     # 注入到微信的 JS 代码
├── web/
│   └── index.html          # Web 管理界面源文件（开发用）
└── pkg/
    └── ...
```

## 启动方式

只需启动 Go 服务即可，前端页面已嵌入：

```bash
sudo go run main.go
```

然后访问 `http://127.0.0.1:2022/`

## 核心功能

### Web 管理界面

现代化的视频号下载管理界面，功能包括：

1. **搜索类型切换** - 支持"搜账号"和"搜视频"两种模式
2. **搜索视频号** - 通过关键词搜索视频号账号
3. **搜索视频** - 直接按标题关键词搜索视频（新功能）
4. **账号列表** - 显示搜索结果，支持选择账号
5. **视频列表** - 显示账号的所有视频，支持分页（每页15条）
6. **视频统计** - 显示每个视频的点赞数、评论数、转发数
7. **批量下载** - 勾选多个视频批量添加到下载队列
8. **清晰度选择** - 支持原画、高清、标清
9. **下载管理** - 侧边栏显示下载进度

### API 端点

#### 搜索接口

```
GET /api/channels/contact/search?keyword=xxx&scene=13
```

| 参数 | 说明 |
|------|------|
| `keyword` | 搜索关键词 |
| `scene` | 搜索类型：`13`=搜账号（默认），`2`=搜视频 |

**返回数据**：
- `scene=13` 时：`infoList` 包含账号列表
- `scene=2` 时：`objectList` 包含视频列表

#### 其他接口

- `GET /api/channels/contact/feed/list?username=xxx&next_marker=xxx` - 获取账号的视频列表
- `POST /api/task/create` - 创建下载任务
- `GET /api/task/list?page_size=200` - 获取下载任务列表

### 数据类型 (`internal/api/types/types.go`)

关键类型：
- `ChannelsObject` - 视频对象，包含 likeCount, commentCount, forwardCount, favCount
- `ChannelsContactSearchResp` - 搜索响应，包含 infoList（账号）和 objectList（视频）
- `ChannelsFeedProfile` - 简化的视频信息，用于前端展示

### 微信 API 调用 (`internal/interceptor/inject/src/downloader.js`)

搜索功能通过注入的 JS 调用微信内部 API：

```javascript
// 搜索请求
var payload = {
    query: data.keyword,
    scene: data.scene || 13,  // 13=账号, 2=视频
    requestId: String(new Date().valueOf()),
};
var r = await WXU.API2.finderSearch(payload);
```

## 最近更新

### 2026-01-29: 按标题搜索视频功能

1. **搜索类型切换** - 前端添加"搜账号/搜视频"切换按钮
2. **视频搜索** - 支持直接按视频标题关键词搜索（scene=2）
3. **前端整合** - Web 界面嵌入到 Go 服务，无需单独启动 Python
4. **类型修复** - 修复 FileSize 字段类型兼容问题（int/string）

#### 相关文件修改

- `internal/api/types/types.go` - 启用 ObjectList 字段，添加 Scene 参数
- `internal/api/handler.go` - 添加 scene 参数支持和首页路由
- `internal/api/routes.go` - 添加 "/" 首页路由
- `internal/channels/client.go` - SearchChannelsContact 支持 scene 参数
- `internal/interceptor/inject/src/downloader.js` - 支持动态 scene 参数
- `internal/api/ui/index.html` - 添加搜索类型切换 UI
- `web/index.html` - 同步更新（开发源文件）

### 2026-01-28: Web 界面增强

1. **视频统计显示** - 每个视频卡片显示点赞、评论、转发数量
2. **数字格式化** - 大数字显示为 "7.3万"、"2.8k" 等格式
3. **下载列表优化** - 支持获取最多200条任务，按状态排序
4. **Toast 提示改进** - 下载提示更准确，自动打开下载面板

## 开发说明

### 修改前端页面

1. 编辑 `web/index.html`
2. 复制到 `internal/api/ui/index.html`
3. 重新运行 `sudo go run main.go`

### 修改注入 JS

1. 编辑 `internal/interceptor/inject/src/` 下的 JS 文件
2. 重新运行 Go 服务

## 注意事项

- 后端 API 地址硬编码为 `http://127.0.0.1:2022`
- WebSocket 用于前端与微信客户端的数据通信
- 视频下载需要解密密钥 (decodeKey)
- 修改前端后需要重新编译/运行 Go 服务才能生效
