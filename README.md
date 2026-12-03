# fantnel-box-web

Fantnel Box 官网（静态站，浅色/深色双主题，无构建、无外部依赖）。

```
index.html            简介
guide/index.html      文档
download/index.html   下载
releases/index.html   更新记录
assets/style.css      样式（CSS 变量 + [data-theme="dark"]）
assets/app.js         主题切换 / 导航 / 入场动画 / 终端打字机 / 目录高亮
assets/logo.svg
.nojekyll             关掉 GitHub Pages 的 Jekyll 处理
```

## 本地预览

```bash
python3 -m http.server 4173      # 或 npx serve .
```

## 部署到 GitHub Pages

Settings → Pages → Source 选 **Deploy from a branch** → 分支 `main`、目录 `/ (root)` → Save。
几十秒后访问 `https://w123y123c123h888.github.io/fantnel-box-web/`。

## 要改的地方

`assets/app.js` 顶部：

```js
const REPO_URL = "https://github.com/your-name/Fantnel_box";
const RELEASE_URL = REPO_URL + "/releases";
```
