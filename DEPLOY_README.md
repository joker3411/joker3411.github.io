# 《凡人百世书》v3.3 · H5 静态托管发布包

本目录已针对手机浏览器与微信内置浏览器完成静态化整理，**解压后无需编译，直接上传全部文件即可通过 HTTPS 链接在微信内点开试玩**。

## 目录结构
- `index.html`：主入口页面（已拆出封面外链、补充 `viewport-fit=cover` 刘海屏适配、防双击缩放与微信分享摘要标签）
- `assets/cover.jpg`：压缩优化后的水墨封面图（用于首屏加速加载与分享缩略图）
- `.nojekyll`：GitHub Pages 静态发布标记（跳过 Jekyll 构建，避免路径异常）
- `404.html`：子路径回退跳转页

---

## 部署方式一：GitHub Pages（免费、适合快速内测）
参考官方文档：[GitHub Pages 快速入门](https://docs.github.com/zh/pages/quickstart)

1. 在 GitHub 新建一个公开仓库（例如 `fanren-baishishu`）。
2. 将本发布包解压后的**全部文件**（确保 `index.html` 和 `assets/` 在仓库根目录）上传并提交到 `main` 分支。
3. 进入仓库 **Settings → Pages**：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main` 与 `/ (root)`，点击 **Save**。
4. 等待 1–2 分钟即可获得 `https://<你的用户名>.github.io/fanren-baishishu/` 链接，直接发到微信群或好友聊天窗口即可点开试玩。

---

## 部署方式二：腾讯云静态网站托管（国内微信打开更快）
参考官方文档：[腾讯云开发 CloudBase 静态网站托管](https://cloud.tencent.com/document/product/876/123943) / [腾讯云 COS 设置静态网站](https://cloud.tencent.com/document/product/436/32670)

1. 登录腾讯云控制台，开通「云开发 CloudBase」环境并进入 **静态网站托管**。
2. 点击「上传文件/文件夹」，把本发布包解压后的 `index.html`、`404.html`、`assets/` 上传至托管根目录。
3. 复制控制台提供的 HTTPS 默认域名（或绑定你已备案的自定义域名），直接发到微信内即可高速打开。
   - *注：若使用腾讯云对象存储 COS（2024 年 1 月 1 日后新建的存储桶），需按文档绑定自定义域名并开启强制 HTTPS，才能在微信浏览器正常渲染网页而非触发下载。*

---

## 本地快速预览
在解压后的根目录打开终端运行：
```bash
python3 -m http.server 8080
```
随后浏览器访问 `http://localhost:8080` 即可验证。

## 微信内试玩说明
- **存档机制**：游戏进度保存在当前域名对应的浏览器 `localStorage` 中；同一台手机在微信内反复点开同一个链接会自动续档。
- **网络依赖**：页面样式与图标通过公共 CDN（Tailwind CSS / Lucide）加载，建议确保测试设备处于联网状态。
