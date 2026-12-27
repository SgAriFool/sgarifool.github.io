# sgarifool.github.io

My Personal Blog via GitHub

创建流程参考: https://pianfan.github.io/build-own-website/

---

# 项目目录分析

### jekyll-now 主题基础结构

- `_includes/`: 可复用的页面组件, 按层级分为三个子目录
  - `layout/`: 页面骨架 (head / meta / nav / footer / svg-icons)
  - `components/`: 内容型组件 (post-meta / pagination / toc / search)
  - `widgets/`: 第三方小部件 (mathjax / giscus / mermaid / busuanzi)
- `_layouts/`: 页面布局模板, `default` 是总壳, `page` / `post` 是中间壳
- `_posts/`: 博客文章, 每个文件对应一篇博客文章
- `_sass/`: 样式 partials, 由 `style.scss` 引入
- `_config.yml`: 配置文件, 用于配置 Jekyll 站点的全局设置, 如站点名称、描述、导航等
- `about.md`: 关于页面
- `index.html`: 站点的首页, 展示文章列表、搜索和分页
- `style.scss`: 样式的入口文件, Jekyll 会把它编译为 `/style.css`
- `tags.html`: 标签页, 展示所有标签及对应文章
- `search.json`: 站内搜索的数据源, 由 simple-jekyll-search 读取
- `assets/`: 文章静态资源, 如图片、头像、favicon 等
- `.gitignore` / `.gitattributes`: Git 忽略规则与换行符规则

### 本地运行

```bash
jekyll s
```

站点由 GitHub Pages 内置的 Jekyll 构建, 仓库中不需要 Gemfile。

### 项目的外观管理

项目使用 `style.scss` 和 `_sass/` 来管理博客的所有外观

- `style.scss` 是入口文件, 靠开头 `---` 触发 Jekyll 编译
- `_sass/` 包含了 `style.scss` 中引用的其他样式文件
  - `_reset.scss`: 重置浏览器默认样式
  - `_open-color.scss`: 提供 `$oc-xxx` 调色板, 在 `_variables.scss` 中使用
  - `_variables.scss`: 业务变量与移动端断点 mixin
  - `_highlights.scss`: 代码高亮样式

### 项目的页面构建

项目的模板放在 `_layouts/` 目录下, 他们的关系如下:

```bash
default.html  ← 唯一的"总壳", 无父布局
     │
     ├── index.html  直接声明 layout: default   → 只套 1 层
     │
     ├── page.html   声明 layout: default       → 是"中间壳"
     │     ├── about.md    (layout: page)      → 套 2 层
     │     └── tags.html   (layout: page)      → 套 2 层
     │
     └── post.html   声明 layout: default       → 也是"中间壳"
           └── _posts/*.md (layout: post)      → 套 2 层
```

`page.html` 适合展示静态页面 (关于页、标签页等), `post.html` 适合展示博客文章。

`default.html` 与 `_includes/` 的引用关系:

```bash
_layouts/default.html
│  ├──> layout/head.html ──> layout/meta.html
│  │     └──> widgets/mathjax.html     (条件: 页面内容包含 $ 公式)
│  ├──> layout/nav.html
│  ├──> components/toc.html            (条件: page.toc == true)
│  ├──> layout/footer.html ──> layout/svg-icons.html
│  ├──> {{ content }}
│  └──> widgets/mermaid.html           (条件: 页面内容包含 mermaid 代码块)

_layouts/post.html
│  ├──> components/post-meta.html      (日期 + 标签)
│  ├──> widgets/giscus.html            (默认开启, comments: false 可关闭)
│  └──> components/pagination.html     (上一篇 / 下一篇)

index.html
│  ├──> components/search.html
│  ├──> components/post-meta.html
│  ├──> components/pagination.html     (分页)
│  └──> widgets/busuanzi.html          (访问统计)
```

### _includes 组件说明

**layout/ 页面骨架**

- `head.html`: 页面的 `<head>`; 当页面渲染内容包含 `$` 公式时按需引入 `widgets/mathjax.html`, 无需在 front matter 中手动开启
- `meta.html`: 字符集、viewport、description、og 等元信息
- `nav.html`: 侧边栏, 包含头像、站名、简介和导航栏
- `footer.html`: 版权声明; 内部引入 `svg-icons.html` 渲染页脚图标 (仅支持 email / github / rss)
- `svg-icons.html`: 页脚社交图标

**components/ 内容型组件**

- `post-meta.html`: 文章日期与标签列表
- `pagination.html`: 首页分页与文章上一篇 / 下一篇
- `toc.html`: 文章目录, 来自 https://github.com/allejo/jekyll-toc
- `search.html`: 基于 simple-jekyll-search 的站内搜索

**widgets/ 第三方小部件**

- `mathjax.html`: MathJax 公式渲染; 任意页面内容包含 `$` 公式时自动加载
- `giscus.html`: Giscus 评论区
- `mermaid.html`: Mermaid 图表渲染; 任意页面正文出现 ` ```mermaid ` 代码块时自动加载, 无需手动配置
- `busuanzi.html`: 不蒜子访问统计

### 文章的 front matter

```yaml
layout: post
title: 文章标题
date: 2024-07-22
tags:
  - tag1
  - tag2
comments: true   # 评论区默认开启, 设为 false 可关闭
toc: true        # 是否显示右侧目录
```
