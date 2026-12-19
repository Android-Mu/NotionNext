---
id: 649108be-ba8a-420c-b13d-6c6ece1f63fb
title: GoldenDict-ng下载：开源词典软件，支持MDX词库，Windows/Mac双版
slug: article/goldendict-ng-dictionary
type: Post
status: Published
category: 软件安装 / 电脑
tags: GoldenDict-ng, GoldenDict, 开源词典, 英语词典软件, MDX词库, 离线词典, 划词翻译, 电脑词典
date: 2026-12-20
lastEditedDate: 2026-12-20T00:00:00.000Z
summary: GoldenDict-ng 26.11.2 版词典软件下载，开源跨平台，支持加载 MDX/MDD、DSL、StarDict 等词库，自带划词取词、全文搜索、TTS 朗读和生词本。夸克与百度网盘提供 Windows 安装包、macOS dmg 和 pdb 调试文件，文中说明各文件用途、词库添加方法与分组设置。
---

查词想同时翻好几本词典，又不想看弹窗广告，开源免费的 GoldenDict-ng 是个省心的选择。它是 GoldenDict 的社区维护版，跨 Windows、macOS、Linux，能直接加载 MDX、DSL、StarDict 等词库离线查词，划词翻译、全文搜索、朗读也自带。这份 GoldenDict-ng 资源是 26.11.2 版，夸克、百度双网盘，含 Windows 安装包、macOS 的 dmg 和调试符号文件。GoldenDict-ng 装完还是空壳，得自己准备词库，下面说清怎么加。

## 1. 资源获取地址

- **夸克网盘**：[https://pan.quark.cn/s/3f1a8c309ed6](https://pan.quark.cn/s/3f1a8c309ed6)
- **百度网盘**：[https://pan.baidu.com/s/1nP1TRW00gquKty0thfnnqg?pwd=8j49](https://pan.baidu.com/s/1nP1TRW00gquKty0thfnnqg?pwd=8j49)

两个网盘放的是同一份文件，哪个下得快用哪个。

## 2. GoldenDict-ng 是什么

GoldenDict-ng 是开源词典软件 GoldenDict 的延续版本，由社区接手维护，版本号里的 ng 就是社区分支的代号。它最核心的用法是把多本词库收进同一个界面：输入一个单词，同一页里并排显示好几本词典的解释，省去在几个软件之间来回切；查过的词自动进历史记录，看中的可以收藏进生词本。

它能读的词库格式很多：MDict 的 MDX/MDD、ABBYY Lingvo 的 DSL、StarDict、Dictd 等常见格式都能直接加载，网上流传的 mdx 词库基本都能往里放。功能上还有划词取词、剪贴板取词、对词库正文做全文搜索、TTS 朗读、在线词典和网站查询、按词典分组等，属于把「查词」这件事做得很细的桌面工具。

## 3. 这个版本包里有什么

资源标的是 26.11.2 版、基于 Qt 6.12.0 构建，按用途分三样：

- **Windows 安装包（installer.exe）**：双击按向导安装，Windows 用户下这个就行。
- **Windows 的 pdb 文件**：调试符号文件，开发和排查崩溃时才有用，普通用户不用管它。
- **macOS 的 dmg（x86_64）**：Intel 芯片的 Mac 直接装；Apple 芯片的 Mac 可以通过 Rosetta 2 运行，想要原生 arm 版得另找。

包里只有程序本体，没有附带词库，所以装完还要接上第 4 节那一步才能真正查词。

## 4. 词库怎么加进去

刚装好的 GoldenDict-ng 是个空壳，直接查词会提示没有可用词典。词库是独立的词典文件——常见的是 .mdx 主文件，可能还配着放图片和发音的 .mdd、调样式的 .css——把它们集中放进一个文件夹，然后打开软件「编辑 → 词典」，在「文件」页把词库目录加进去，回到「词典」页勾选要启用的词库、拖动排好显示顺序，再查词就能看到多本词典并排的结果了。

有几个设置建议顺手打开：**分组**——把英汉、英英、专业词典分到不同组，查词时按需切换，不用一屏堆几十本；**划词取词 / 剪贴板取词**——在浏览器、PDF 阅读器里选中单词或复制一下，GoldenDict-ng 就弹出释义窗口，读外刊时最实用；**全文搜索**——需要先给词库建好索引，建完之后能搜例句和释义正文，不只是查词头。

## 5. 适合什么样的读者

需要同时对照多本词典的英语学习者——考研、四六级、雅思托福、翻译练习都能用；讨厌商业词典的会员弹窗、想要纯离线查词的人；喜欢折腾词库、想自己攒一套专属词典库的人。注意它是桌面端软件，这次分享的包里只有 Windows 和 macOS 版本，手机端不在其中。

## 6. 相关推荐

- [**浏览器插件合集免费下载（查词翻译/广告拦截/油猴/AI/下载神器/搜索等15类），Chrome+Edge一键安装**](https://okfinish.com/article/browserplug) —— 浏览器里的查词翻译插件，和桌面端 GoldenDict-ng 一个管线上、一个管本地，搭着用顺手。
- [**英语四六级网课+历年真题（含解析）备考资料合集，备考复习更省时间**](https://okfinish.com/article/english-46) —— 词典配真题，备考四六级时查完词直接去做题巩固。
- [**TED演讲合集（2010-2026）下载：15年精选视频+100篇演讲稿，英语学习必备资源**](https://okfinish.com/article/ted) —— 拿演讲稿精读，遇到生词直接划词查，配合 GoldenDict-ng 刚好。

## 7. 资源地址

看到这里如果要直接拿资源，链接再放一次，不用往回翻：

- **夸克网盘**：[https://pan.quark.cn/s/3f1a8c309ed6](https://pan.quark.cn/s/3f1a8c309ed6)
- **百度网盘**：[https://pan.baidu.com/s/1nP1TRW00gquKty0thfnnqg?pwd=8j49](https://pan.baidu.com/s/1nP1TRW00gquKty0thfnnqg?pwd=8j49)
