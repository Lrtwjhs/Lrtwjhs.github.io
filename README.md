<p align="center">
  <img src="docs/screenshots/banner.png" alt="Lrtwjhs's Blog" width="100%">
</p>

<h1 align="center">Lrtwjhs's Blog</h1>

<p align="center">
  曾游北京，现居杭州 · 记录代码、阅读与折腾
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hexo-%E9%A9%B1%E5%8A%A8-0E83CD" alt="Hexo">
  <img src="https://img.shields.io/badge/NexT-Pisces%20v5.1.3-1E90FF" alt="NexT Pisces">
  <img src="https://img.shields.io/badge/GitHub%20Pages-%E5%9C%A8%E7%BA%BF-222222?logo=githubpages&logoColor=white" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/%E6%96%87%E7%AB%A0-29%20%E7%AF%87-B03A2E" alt="29 篇文章">
</p>

<p align="center">
  <a href="https://lrtwjhs.github.io/">在线访问</a> ·
  <a href="https://lrtwjhs.github.io/archives/">归档</a> ·
  <a href="https://lrtwjhs.github.io/projects/">项目</a> ·
  <a href="https://lrtwjhs.github.io/about/">关于</a>
</p>

## 一、这是什么

这是我的个人博客，基于 Hexo 生成、NexT.Pisces 主题渲染，托管在 GitHub Pages。内容以技术笔记为主，也放一些阅读、项目与日常记录。

- 站点地址：[https://lrtwjhs.github.io](https://lrtwjhs.github.io)
- 当前规模：29 篇文章 · 5 个分类 · 9 个标签
- 时间跨度：2016 – 2020
- 站内提供归档、标签、分类、项目与关于页面，并支持 Algolia 搜索

> 本仓库保存的是 Hexo 构建后的静态站点（HTML / CSS / JS / 图片），不是 Hexo 源工程。改文章需要回到本地 Hexo 源目录重新生成后再提交。

## 二、内容板块

| 板块 | 路径 | 内容 |
|---|---|---|
| 首页 | `/` | 最新文章列表 |
| 归档 | `/archives/` | 按时间排列的全部文章 |
| 标签 | `/tags/` | 按标签聚合 |
| 分类 | `/categories/` | 按分类聚合 |
| 项目 | `/projects/` | 在线演示与练习项目 |
| 关于 | `/about/` | 个人简介与站点说明 |

### 项目页里的 Demo

- [Gobang](https://lrtwjhs.github.io/demo/Gobang) —— Canvas 五子棋
- [2048](https://lrtwjhs.github.io/demo/2048/) —— HTML + CSS + jQuery
- [Vue-ele](https://lrtwjhs.github.io/demo/ele) —— Vue 2 仿饿了么

## 三、技术栈

- **Hexo**：静态博客生成器，文章与页面在本地生成
- **NexT.Pisces v5.1.3**：站点主题，侧边栏 + 双栏布局
- **GitHub Pages**：`master` 分支直接托管构建产物
- **Algolia**：站内搜索索引
- **atom.xml**：内置 Atom 订阅源

## 四、界面

<p align="center">
  <img src="docs/screenshots/home.png" alt="博客文章页" width="100%">
</p>

## 五、本地预览

仓库是纯静态站点，不需要安装任何依赖：

```bash
# 在仓库根目录起一个静态服务
python -m http.server 8000

# 浏览器访问
# http://localhost:8000/
```

也可以直接双击 `index.html`，但归档、标签等相对链接在 `file://` 下可能表现不一致，建议用本地服务。

## 六、目录结构

```
Lrtwjhs.github.io/
├── index.html                 首页
├── atom.xml                   Atom 订阅源
├── 2016/ 2017/ 2018/ 2020/    按年份归档的文章页
├── archives/                  归档页
├── categories/                分类页
├── tags/                      标签页
├── projects/                  项目页
├── about/                     关于页
├── demo/                      在线演示
├── css/ js/ lib/              主题样式与脚本
├── images/ img/               站点图片与文章配图
└── docs/screenshots/          README 展示图
```

## 七、更新方式

1. 在本地 Hexo 源目录写文章
2. `hexo generate` 生成静态文件
3. 把生成结果同步到本仓库并提交
4. GitHub Pages 自动发布

## 八、说明

- 文章中的代码与命令按当时环境记录，部分内容可能随版本变化而失效
- 站点主题与插件版本以 `index.html` 中的 Hexo / NexT 配置为准
- 本仓库未声明开源许可证，文章版权归作者所有

---

<p align="center">
  <sub>要么旅行，要么读书，身体和灵魂总有一个在路上 —— © Lrtwjhs</sub>
</p>
