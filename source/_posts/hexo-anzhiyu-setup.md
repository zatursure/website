---
title: Hexo + 安知鱼主题建站记录
date: 2026-12-25 01:00:00
categories:
  - 博客搭建
tags:
  - Hexo
  - Anzhiyu
description: 记录一下这个站是怎么搭的，Hexo 8 + 安知鱼主题，部署在 Cloudflare，评论用的 Twikoo。
cover: /img/hexo-anzhiyu-cover.webp
top_img: /img/hexo-anzhiyu-cover.webp
comments: true
---

## 前言

站搭好挺久了，一直没写东西，今天补一篇建站记录。用的 Hexo + 安知鱼主题，部署在 Cloudflare。

我对博客的要求不高，能写 Markdown 就行，不想维护服务器和数据库，所以静态站正合适。主题选安知鱼主要是看中它功能全，友链、装备、关于页这些都有现成的，不用自己写页面。缺点是配置项巨多，`_config.anzhiyu.yml` 一千多行，第一次看直接懵了，后来发现大部分不用动，改自己需要的就行。

官方文档在这，配置拿不准的去翻：https://docs.anheyu.com/

<!-- more -->

## 1. 初始化

先装 Node 和 Git，这个就不展开了。

```bash
npm install -g hexo-cli
hexo init blog
cd blog
npm install
```

然后拉主题：

```bash
git clone -b main https://github.com/anzhiyu-c/hexo-theme-anzhiyu.git themes/anzhiyu
```

打开根目录的 `_config.yml`，把主题改掉：

```yaml
theme: anzhiyu
language: zh-CN
timezone: 'Asia/Shanghai'
```

安知鱼需要 pug 和 stylus 渲染器，不装的话启动就报错：

```bash
npm install hexo-renderer-pug hexo-renderer-stylus --save
```

还有一步很重要，把主题的配置文件复制到根目录，改名 `_config.anzhiyu.yml`：

```bash
cp -rf ./themes/anzhiyu/_config.yml ./_config.anzhiyu.yml
```

之后所有主题配置都改这个文件，更新主题的时候不会把自己的配置冲掉。

本地跑起来看看：

```bash
hexo cl; hexo g; hexo s
```

打开 http://localhost:4000 ，能看到页面就说明通了。

## 2. 改配置

`_config.yml` 里先把站点信息填了：

```yaml
title: Zatursureの小窝
subtitle: '记录技术、配置和持续成长'
description: '一句话介绍'
author: Zatursure
url: https://zatursure.com
permalink: posts/:title/
```

description 别留空，我之前就是空的，分享出去卡片一片空白，后来才补上。

主题配置 `_config.anzhiyu.yml` 里我主要动了这几个地方：

- `menu` 导航菜单
- `social` 社交图标，GitHub 链接
- `avatar` 头像，`effect: true` 头像会转
- `default_cover` 文章没封面时用的默认图
- `comments` 评论系统，下面说

友链、装备、关于页的数据不在配置文件里，在 `source/_data/` 下面，`link.yml`、`equipment.yml`、`about.yml`。注意这些页面光有数据文件还不够，`source/` 下面还得有对应的 `index.md`，比如 `source/link/index.md`，不然点进去是 404。

## 3. 写文章

```bash
hexo new "文章标题"
```

在 `source/_posts/` 下面生成 md 文件，头部长这样：

```yaml
---
title: 文章标题
date: 2026-12-25 01:00:00
categories:
  - 博客搭建
tags:
  - Hexo
description: 摘要，列表页会显示
cover: https://example.com/cover.jpg
comments: true
---
```

正文里加 `<!-- more -->` 可以控制列表页显示到哪。

## 4. 评论

静态站没后端，评论得外接。我用的 Twikoo，后端部署在 Cloudflare Workers + D1，主题里填个地址就行：

```yaml
comments:
  use: Twikoo

twikoo:
  envId: https://twikoo.zako.net.cn
```


## 5. 部署

```bash
hexo generate
```

产物在 `public/`。我把仓库放 GitHub，推代码自动构建部署到 Cloudflare，域名也托管在那。静态站走 CDN 打开很快，免费额度对个人站完全够。

www 子域名记得单独加一条 301 跳转到根域名，不然 www 是打不开的。

## 最后

搭站本身不难，一个晚上够了。难的是之后真写东西，这个站建好之后躺了好几个月只有一篇模板文，今天才算开始。

有问题评论区见。
