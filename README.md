# 雅思 90 天离线词卡 PWA (GitHub Pages 版)

零境外 CDN、支持 iPhone 断网秒开、Anki SM-2 记忆曲线 + 听力听写 + 同义替换快练 + 通勤磨耳朵 + 词根记忆法。

## 首次部署到 GitHub Pages（3 分钟）

1. 在 GitHub 新建一个 **Public** 仓库（如 `ielts-cards`）。
2. 将压缩包解压后的**全部文件和 `words` 文件夹**直接上传到仓库根目录并 Commit。
3. 进入仓库 **Settings → Pages → Branch**，选择 `main` 与 `/ (root)`，点击 **Save**。
4. 等待 1–2 分钟获取网址 `https://<你的用户名>.github.io/ielts-cards/`。
5. 用 **iPhone Safari** 打开该网址 → 点击底部分享按钮 → **「添加到主屏幕」**。

## 后续更新 Day 2 – Day 90 词库（两种方式任选）

- **方式一（推荐，自动云端同步）**：将每周/每日收到的 `day02.json` 等文件传进仓库的 `words/` 目录，并把 `words/manifest.json` 中对应天数的 `"available"` 改为 `true`。手机打开 App 自动同步，无需复制粘贴。
- **方式二（随时应急导入）**：打开 App 右上角「数据与同步」按钮，直接粘贴推送的 JSON 词包，点击「合并导入新词」，原有复习进度与个人笔记完全保留。
