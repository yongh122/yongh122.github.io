# 田永好 · 个人主页

简洁、轻快的求职个人网站。纯 HTML / CSS / JavaScript，零依赖、零构建，双击 `index.html` 即可在浏览器中打开。

## 目录结构

```
portfolio/
├── index.html              # 页面内容（所有文字都在这里，直接改这个文件）
├── README.md
└── assets/
    ├── css/style.css       # 样式（配色、布局、动效）
    ├── js/main.js          # 交互（主题切换、滚动动画、数字滚动、一键复制）
    ├── img/photo.png       # 头像（从简历中裁出）
    └── resume.pdf          # 简历 PDF（点击"下载简历"时打开）
```

## 日常修改

| 想改什么 | 改哪里 |
| --- | --- |
| 文字内容（经历、技能、自我评价等） | `index.html`，每个区块都有 `<!-- ==== 区块名 ==== -->` 注释 |
| 更换头像 | 用同名文件覆盖 `assets/img/photo.png`（建议竖版证件照，宽高比约 222:252） |
| 更换简历 | 用同名文件覆盖 `assets/resume.pdf` |
| 主色 / 背景色 | `assets/css/style.css` 顶部的 `:root` 变量：`--accent`（钴蓝主色）、`--gold`（金色点缀）、`--bg`（暖纸底色） |
| 暗色模式配色 | 同一文件中的 `[data-theme="dark"]` 变量组 |

## 部署到 GitHub Pages（免费、获得公开链接）

1. 在 GitHub 新建一个仓库，例如 `tianyonghao.github.io`（想用 `用户名.github.io` 直接访问就这样命名；用其他名字也可以，地址会变成 `用户名.github.io/仓库名`）。
2. 把 `portfolio` 文件夹里的**全部内容**（`index.html`、`assets/`）上传到仓库根目录。
3. 打开仓库 **Settings → Pages**，`Source` 选 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存。
4. 等待 1–2 分钟，访问 `https://用户名.github.io/` 即可；把这个链接放进简历"项目链接"或邮件签名里。

也可以拖到 Vercel / Netlify / Cloudflare Pages，导入仓库后无需任何构建设置即可上线。

## 小提示

- 站点不含任何统计脚本和外部字体请求，国内访问速度快。
- 电话、邮箱目前公开展示在页面上；如果不想公开，删掉 `index.html` 中"联系我"区块里对应的一行即可。
- 页面右上角可以切换深浅色主题，选择会保存在访客浏览器本地。
