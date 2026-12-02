# Merry Christmas · 粒子圣诞树

单文件纯前端页面，零依赖、零外链，双击 `index.html` 即可离线运行。

## 页面内容
- Canvas 3D 螺旋粒子圣诞树（1600 颗针叶粒子 + 4 条 LED 灯串 + 38 颗彩色装饰球）
- 树顶旋转星形顶饰与光芒
- 全屏飘雪、地面冷光晕、暗角
- 交互：拖动旋转、滚轮缩放

## 本地打开
双击 `index.html`，或在浏览器地址栏输入文件路径。

## 部署到 GitHub Pages（网页上传，最快）
1. 登录 GitHub，右上角 `+` → New repository，仓库名如 `christmas-tree`，可见性选 Public，创建。
2. 在仓库页点 `Add file` → `Upload files`，把 `index.html` 拖进去，Commit changes。
3. 进入 `Settings` → 左侧 `Pages` → `Build and deployment`：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，Save。
4. 等 1～2 分钟刷新页面，顶部出现地址：`https://<你的用户名>.github.io/christmas-tree/`

## 部署到 GitHub Pages（命令行）
```bash
git init
git add index.html
git commit -m "add christmas tree page"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree.git
git push -u origin main
```
推送后同样到 `Settings → Pages` 选择 `main` 分支根目录即可。

> 说明：仓库必须 Public 才能使用免费版 Pages；私有仓库的 Pages 需要 GitHub Pro 及以上。
