# AceZIP 下载网页

本目录是一个可以直接部署的静态下载站点，当前页面版本为 1.8.3。

- `index.html`：下载首页
- `assets/`：Logo、截图、favicon 和样式
- `downloads/`：1.8.3 的发布包、校验文件、使用说明与许可（离线备用）

`index.html` 打开后会读取
`https://api.github.com/repos/aceliu-bot/AceZIP/releases/latest`，把版本号和下载按钮更新为
GitHub 最新 Release 的 `AceZIP-<版本号>.zip` 与 `SHA256SUMS.txt`；请求失败时保留页面中
写好的 1.8.3 链接。

## 本地预览

直接双击 `index.html` 即可查看，也可以在本目录运行 `python -m http.server` 后访问
<http://localhost:8000/>。

## 发布到 GitHub Pages（公网地址）

目标地址：<https://aceliu-bot.github.io/AceZIP/>

1. 把本目录的内容推送到 `aceliu-bot/AceZIP` 仓库的 `web/` 目录，保持 `index.html`
   位于 `web/` 下。
2. 在仓库 **Settings → Pages** 的 “Build and deployment” 中，Source 选择
   “Deploy from a branch”，Branch 选择 `main`，目录选择 `/web`，保存。
3. 等待 Actions 中的 `pages build and deployment` 完成，访问
   <https://aceliu-bot.github.io/AceZIP/>。

以后发布新版本时，只需要在 GitHub 创建 Release 并上传
`AceZIP-<版本号>.zip` 和 `SHA256SUMS.txt`（文件名固定），页面会自动显示最新版本。
“更新内容”卡片是手写内容，需要时同步修改 `index.html` 中对应部分。

## 更新检查配置

当前版本的“检查新版本”按钮支持以下两个入口：

1. 编译期：`src/AceZIP/UpdateChecker.cs` 中的 `DefaultFeedUrl` 已指向本仓库的 `releases/latest` API
2. 用户配置：在 `%APPDATA%\AceZIP\settings.ini` 中设置

```ini
UpdateFeedUrl=https://api.github.com/repos/aceliu-bot/AceZIP/releases/latest
```

更新源返回的 JSON 需要包含 `tag_name` 和 `html_url` 字段。AceZIP 1.8.2 起的应用内
更新还会读取 `assets`：Release 中必须同时上传 `AceZIP-<版本号>.zip` 和
`SHA256SUMS.txt`。GitHub Releases 的 `releases/latest` 响应天然满足这个要求。

Release 的标题和描述可以留空；GitHub 会使用标签名作为标题，AceZIP 的更新检查只读取
标签版本和资产文件，不依赖发布说明。
