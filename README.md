# YIFAN · AI 简历作品集网站

提示词工程师 / 全栈 AI 开发者的个人简历作品集，新粗野主义（Neo-Brutalism）风格。

## 预览

- 在线设计稿（Ardot）：https://ardot.tencent.com/file/714731025500988
- 设计稿整页预览：`assets/design-preview.png`

## 特性

- 七屏单页：导航 / Hero / 履历 / AI作品集 / 关于我 / 联系我 / Footer
- 新粗野主义视觉：0 圆角、2px 硬边框、无阴影渐变、荧光绿 #C7F23D 点睛、超大字号紧字距
- 交互：导航锚点 + 滚动高亮、作品集筛选、数字滚动动画、联系表单、暗色/亮色切换、悬浮 AI 助手（占位）
- 响应式：桌面双栏 / 移动端单栏 + 汉堡菜单

## 技术栈

- 纯 HTML + CSS + JS，单文件，无构建、无依赖
- 字体：Space Grotesk（Google Fonts）+ 中文黑体回退
- CSS 变量实现主题切换

## 本地运行

双击 `index.html` 即可在浏览器打开；或起一个静态服务器：

```bash
python -m http.server 8000
```

## 部署

任意静态托管（GitHub Pages / Vercel / Netlify / CloudStudio）直接上传 `index.html` 即可。

## 待替换占位

- 姓名代号 `YIFAN`
- 公司 / 学校名
- 邮箱 `hi@yifan.dev`
- 社交 handle（`@yifan-dev` 等）
- 「下载简历 PDF」按钮的真实链接
- 微信二维码
- 悬浮 AI 助手的 RAG 后端

## 目录结构

```
├── index.html            # 网页本体（单文件）
├── README.md
└── assets/
    └── design-preview.png  # Ardot 画布整页预览
```
