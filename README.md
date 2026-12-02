---
home: true
heroImage: /images/00-站点与公共/多媒体教学Wiki-标志.png
heroText: 多媒体教学Wiki
tagline: 一线教师和电教委员关于多媒体电脑的使用问题
actionText: 开始使用 →
actionLink: /开始.html
features:
- title: 教学软件使用说明
  details: Windows系统、希沃软件、浏览器、Office软件等使用教程
- title: 教学硬件使用说明
  details: 电脑配置、外设设备等硬件使用说明
- title: 常见问题解决
  details: 触摸屏问题、软件卡顿、显示问题等常见问题解决方案
---

# 多媒体教学 Wiki

`project-campus-ops` 是一套面向一线教师和电教委员的中文图文指南，帮助读者使用教室里的多媒体电脑和希沃一体机，并排查课堂上常见的设备和软件故障。站点使用 VuePress 1 将 Markdown 文档构建为静态网页。

## 阅读指南

第一次使用可以从[开始](./开始.md)了解 Wiki。需要查找某个软件、设备或故障时，可以直接打开[教程目录](./目录.md)。

| 章节 | 内容 |
| --- | --- |
| 教学软件 | Windows 开始菜单、应用窗口与触摸键盘，希沃白板、轻白板、视频展台，Edge、PowerPoint、Word 和 PDF 文件 |
| 教学硬件 | 希沃一体机的按键、插槽和快捷操作，以及视频展台和其他摄像头 |
| 电脑操作逻辑 | 触摸、右键菜单、选定与打开、拖动、复制粘贴、刷新和重启等基础操作 |
| 常见故障 | 触摸屏异常、软件无响应、希沃 PPT 工具无法启动、展台画面异常，以及亮度、音量和文件显示问题 |
| 高级技巧 | 快捷键、希沃管家、命令提示符与 PowerShell，以及 Windows 安全和网络设置 |

## 本地预览与构建

使用 Node.js 18 和 npm，与仓库的 GitHub Actions 构建环境保持一致。在仓库根目录运行：

```bash
npm ci
npm run dev
```

打开终端显示的本地地址，默认是 `http://localhost:8080/`。

运行 `npm run build` 生成静态站点，输出位于 `.vuepress/dist/`。

## 项目结构

```text
.
├── README.md                     # 仓库说明和站点首页
├── 开始.md                       # Wiki 介绍与声明
├── 目录.md                       # 站点教程索引
├── 管理员联系方式.md             # 反馈与编辑入口
├── docs/                         # 按上述五个章节存放 Markdown 教程
├── .vuepress/
│   ├── config.js                 # 站点配置、顶部导航与侧边栏
│   └── public/images/            # 按章节归档的截图和插图
├── .github/workflows/deploy.yml  # GitHub Pages 部署流程
├── package.json                 # 本地预览和构建命令
└── package-lock.json            # npm 依赖锁定文件
```

## 维护教程

1. 在 `docs/` 对应章节编辑或新增 Markdown。教程通过文件头部的 `permalink` 指定站点访问地址，移动文件时可以保留原有链接。
2. 将截图放入 `.vuepress/public/images/` 下对应的章节目录，正文使用 `/images/章节目录/文件名.png` 引用。
3. 新增或移动教程时，核对 `目录.md` 的页面链接和 `.vuepress/config.js` 的侧边栏源文件路径。使用本地预览检查页面、图片和导航。

勘误、反馈和编辑相关事宜请查阅[管理员联系方式](./管理员联系方式.md)。
