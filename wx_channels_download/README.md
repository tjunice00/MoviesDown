# 微信视频号下载器

体积小、使用简单、支持 macOS 和 Windows 系统。

## 使用说明

下载[构建包](https://github.com/ltaoo/wx_channels_download/releases)，**以管理员身份运行**，首次打开会自动安装证书，然后启动服务。

当终端提示「代理服务启动成功」就说明可以使用了。

![正常使用](./docs/assets/app_screenshot1.png)

> 已安装证书会跳过安装证书步骤。

打开微信 PC 端，点击需要下载的视频，在视频下方的操作按钮一栏，会多出一个下载按钮，如下所示

![视频下载按钮](./docs/assets/screenshot1.png)

如果没有，在页面侧边或底部会有悬浮按钮，拥有相同的功能

| 首页推荐 | 视频详情页 |
| --- | --- |
| ![首页推荐](docs/assets/fixed_btn1.jpg) | ![视频详情页](docs/assets/fixed_btn2.jpg) |


等待视频开始播放，然后暂停视频，点击下载按扭即可下载视频。下载成功后，会在上方显示已下载的文件，下载文件名最后面会标志该视频质量。

![视频下载成功](./docs/assets/screenshot2.png)

下载按钮默认会下载视频号默认质量的视频（即当前播放的视频，一般都是体积最小的），可以在下拉菜单下载其他质量的视频
<br>
不同视频这里显示的选项是不同的，没有找到对 xWT111 具体的说明，属于什么分辨率、尺寸多大等等。
<br>
经过测试，如果原始视频有 104MB，这里尺寸最大的是 xWT111 为 17MB，最小的是 xWT98 为 7MB。

![不同质量视频尺寸统计](./docs/assets/screenshot14.png)

仅供参考。


## Web 管理界面

除了微信内嵌的下载按钮，还提供了独立的 Web 管理界面，支持批量下载和按标题搜索视频。

### 功能特性

- **搜索类型切换** - 支持"搜账号"和"搜视频"两种模式
- **搜索视频号** - 通过关键词搜索视频号账号
- **搜索视频** - 直接按视频标题关键词搜索视频（新功能）
- **视频列表浏览** - 分页显示账号的所有视频（每页15条）
- **视频统计信息** - 显示每个视频的点赞数、评论数、转发数
- **批量选择下载** - 勾选多个视频一键添加到下载队列
- **清晰度选择** - 支持原画、高清、标清三种质量
- **下载进度管理** - 侧边栏实时显示下载进度

### 界面预览

![Web管理界面](./docs/assets/web_interface.png)

### 使用方法

1. 启动服务：`sudo go run main.go`
2. 打开浏览器访问 `http://127.0.0.1:2022/`
3. 选择搜索类型：
   - **搜账号** - 输入视频号名称，搜索账号后查看其视频列表
   - **搜视频** - 直接输入视频标题关键词，搜索相关视频
4. 勾选需要下载的视频，点击"开始下载"

## 开发说明

以管理员身份启动终端，然后运行：

```bash
sudo go run main.go
```

访问 `http://127.0.0.1:2022/` 即可使用 Web 界面。

### 修改前端页面

```bash
# 1. 编辑 web/index.html
# 2. 复制到嵌入目录
cp web/index.html internal/api/ui/index.html
# 3. 重新运行服务
sudo go run main.go
```

## 打包

### windows

```bash
go build -ldflags="-s -w"
```

打包后可以使用 `upx` 压缩，进一步减小体积

```bash
upx wx_channel
```

### macOS

```bash
CGO_ENABLED=1 GOOS=darwin SDKROOT=$(xcrun --sdk macosx --show-sdk-path) go build -trimpath -ldflags="-s -w" -o wx_video_download
```

```bash
CGO_ENABLED=1 GOOS=darwin GOARCH=amd64 SDKROOT=$(xcrun --sdk macosx --show-sdk-path) go build -trimpath -ldflags="-s -w" -o wx_video_download
```
 
### Linux

```bash
# CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o wx_video_download

$env:CGO_ENABLED=0; $env:GOOS="linux"; $env:GOARCH="amd64"; go build -trimpath -ldflags="-s -w" -o wx_video_download

upx --best --lzma wx_video_download
```

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags="-s -w" -o wx_video_download
```

## 更新日志

### 2026-01-29

- **新增**: 按标题搜索视频功能，支持直接输入关键词搜索视频
- **新增**: 搜索类型切换（搜账号/搜视频）
- **优化**: Web 界面嵌入到 Go 服务，无需单独启动 Python
- **优化**: 只需运行 `sudo go run main.go` 即可访问 Web 界面

### 2026-01-28

- **新增**: Web 管理界面视频统计显示（点赞、评论、转发数）
- **新增**: 大数字格式化显示（如 7.3万、2.8k）
- **优化**: 下载列表支持获取最多 200 条任务
- **优化**: 下载任务按状态排序（下载中 > 等待中 > 已完成）
- **修复**: 视频卡片信息显示被截断的问题
- **修复**: 下载提示信息更准确

## 感谢

前端解密部分参考自
<br>
https://github.com/kanadeblisst00/WechatVideoSniffer2.0
<br>

后端解密代码来自
<br>
https://github.com/Hanson/WechatSphDecrypt


## ⚠️ 免责声明

```text
本项目为开源项目
仅用于技术交流学习和研究的目的
请遵守法律法规,请勿用作任何非法用途
否则造成一切后果自负
若您下载并使用即视为您知晓并同意
```
