# 世界杯预测局

一个纯静态网页小工具，可以放到 GitHub Pages 后分享给朋友。

## 文件

- `index.html`: 应用本体
- `results-template.json`: 赛果同步模板

## GitHub Pages 部署

### 方法一：网页上传

1. 打开 https://github.com/new
2. Repository name 填 `world-cup-predictor`
3. 选择 Public
4. 创建仓库
5. 上传 `index.html` 和 `results-template.json`
6. 进入仓库的 Settings -> Pages
7. Source 选择 `Deploy from a branch`
8. Branch 选择 `main`，Folder 选择 `/root`
9. 保存，等 1-2 分钟
10. 打开 GitHub 给出的 Pages 地址，例如 `https://你的用户名.github.io/world-cup-predictor/`

### 方法二：命令行

先在 GitHub 上创建一个空仓库，然后在本目录运行：

```bash
git init
git add index.html results-template.json README.md
git commit -m "Add world cup predictor"
git branch -M main
git remote add origin https://github.com/你的用户名/world-cup-predictor.git
git push -u origin main
```

然后去 Settings -> Pages 开启 Pages。

## 重要说明

这个版本是纯静态网页。每个人打开链接后，数据保存在自己的浏览器里，不会自动汇总到同一个排行榜。如果要所有朋友各自在手机上填预测、自动汇总到同一个排行榜，需要再接一个数据库或后端服务。
