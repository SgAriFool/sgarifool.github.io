# sgarifool.github.io

My Personal Blog via GitHub

创建流程参考: https://pianfan.github.io/build_own_website/

---

# 项目目录分析

### 原本 jekyll-now 主题自带的文件

- `_includes/`: 包含了 Jekyll 站点的全局布局文件, 用于在博客文章中重复使用相同的代码
- `_layouts/`: 包含了 Jekyll 站点的全局布局文件, 用于定义博客文章的布局和样式
- `_posts/`: 包含了博客文章的文件, 每个文件对应一篇博客文章
- `_sass/`: 包含了 Jekyll 站点的全局样式文件, 用于定义博客文章的样式
- `_config.yml`: 配置文件, 用于配置 Jekyll 站点的全局设置, 如站点名称、描述、作者信息等
- `about.md`: 关于页面的文件, 用于展示作者的个人信息和联系信息
- `index.html`: 站点的首页, 用于展示博客文章和导航
- `style.css`: 站点的全局样式文件, 用于定义博客文章的样式, 如字体、颜色、布局等


### 由于使用了 simple-jekyll-search 插件, 所以需要添加的文件:

- ~~`js/`: 包含了 simple-jekyll-search 插件的 JavaScript 文件, 用于在博客文章中添加搜索功能~~
  - 像 `simple-jekyll-search.min.js` 这样的 js 文件, 好像也可以通过引用一个在线的 js 文件来实现
  - 看需不需要将所有的 js 文件都添加到 `js/` 目录下, 可以根据实际情况来判断
  - 或者删除所有的 js 文件, 直接引用一个在线的 js 文件来实现
  - 目前的做法是删掉了
- `search.json`: 包含了博客文章的 JSON 文件, 用于在博客文章中添加搜索功能

### 其他文件
- `assets/`: 包含了博客文章的静态资源, 如图片、视频等
- `tags.html`: 包含了博客文章的标签页面, 用于展示博客文章的标签和分类 (这个之前是 `tags/index.html`, 我这里简化了)
- `.gitignore`: 用于管理 git 仓库, 避免将一些文件提交到仓库中


# 关于项目文件更详细的分析

### 项目的外观管理

项目使用 `style.scss` 和 `_sass/` 来博客的所有外观

- `style.scss` 是入口文件, 靠开头 --- 触发 Jekyll 编译
- `_sass/` 包含了 `style.scss` 中引用的其他样式文件
  - `_reset.scss`: 用于重置博客文章的默认样式, 如字体、颜色、布局等
  - `_open-color.scss`: 提供 $oc-xxx 调色板, 在 `variables.scss` 中使用
  - `_variables.scss`: 业务变量, 放在 `style.scss` 的最开头
  - `_highlight.scss`: 用于定义博客文章的代码高亮样式

### 项目的页面构建

项目的模板放在 `_layouts/` 目录下, 他们的关系如下:

``` bash
default.html  ← 唯一的"总壳"，无父布局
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

而 page.html 和 post.html 的区别是:
- page.html 适合用于展示静态页面的, 如关于页面、标签页面等
- post.html 适合用于展示博客文章的, 如博客文章页面

_includes/ 目录里存放的都是一些组件, 用于在博客文章中重复使用相同的代码, 他们的引用关系如下:

```bash
_default-layouts-/_layouts/default.html
│  ├──> head.html ──> meta.html
│  │                └──> fonts.html
│  ├──> nav.html ──> footer.html ──> svg-icons.html
│  ├──> toc.html        (条件: page.toc==true)
│  └──> footer.html
│
/_layouts/post.html
│  ├──> giscus.html     (评论区)
│  └──> mermaid.html    (图表)
│
index.html
   ├──> search.html     (站内搜索)
   └──> busuanzi.html   (访问统计)
```

具体来讲在构建 html 时, 会有一些布局, 比如页头、页脚、导航栏等, 他们被拆分成单独的文件, 放在 `_includes/` 目录下: 
- `header.html`: 用于在博客文章中添加页头
- `footer.html`: 用于在博客文章中添加页脚
- `nav.html`: 用于在博客文章中添加导航栏 (比如头像, 名字等)

在构建 html 时还会引入一些组件, 他们都放在 `_includes/` 目录下, 用于在博客文章中重复使用相同的代码:
- `search.html`: 用于在博客文章中添加搜索功能
- `busuanzi.html`: 用于在博客文章中添加访客统计功能
- `mermaid.html`: 用于在博客文章中添加 Mermaid 图表功能
- `giscus.html`: 用于在博客文章中添加 Giscus 评论功能




