---
title: '项目页新增待办介绍'
type: 'feature'
created: '2026-12-04'
status: 'done'
route: 'one-shot'
baseline_commit: '7e14775b6c88f63c6219bf8d0c8391000679dd43'
---

# 项目页新增待办介绍

## Intent

**Problem:** 项目页缺少「待办」应用的介绍。用户要求沿用现有样式和中、日、英三语结构，只在 Agawa-HP 本地实现与预览，确认前不得推送、开 PR、部署或更新远端。

**Approach:** 在三语项目列表末尾追加 `todo-pwa`，依据源项目 README 和 1.4.0 更新记录介绍离线安装、五色重要度、24 小时归档、目标拆分、7 天统计、想法状态与本地备份。采用源应用图标；显示版本而不编造发布日期。项目渲染器支持第二个源码入口，并修正语言切换丢失定位锚点的问题。原有三个项目的内容与首页精选顺序保持一致，源应用未修改。

本地预览：`http://127.0.0.1:8140/works.html?lang=zh#todo-pwa`。在仓库根目录运行 `python server.py --port 8140` 可重新启动；将 `lang` 改为 `en` 或 `ja` 可预览另两种语言。

验证：三语 JSON 可解析，新增项以外的数据与基线语义一致；JavaScript 语法与差异空白检查通过。实际浏览器检查中、英、日各 390/1280 宽度共六种状态，四个项目与两个新链接正确、无横向溢出；图标已加载。点击语言按钮后保留 `#todo-pwa`，首页仍展示原有三个精选项目，浏览器未记录错误。外部链接核对为用户指定的体验与源码地址，本轮未重新验证应用的离线行为。

独立审查提出 12 条意见，修正了英文语法、归档时机说明、重要度排序、想法颜色、备份覆盖和重复版本号六项；其余六项涉及未提供的日期、额外截图或动机、非本次引入的链接策略及过度扩展，未纳入。本地预览发现的定位锚点问题另行修正。

## Suggested Review Order

- 先审核中文介绍和链接，再对照英文、日文的含义。
  [site.zh.json](../../assets/data/site.zh.json#L103)
  [site.en.json](../../assets/data/site.en.json#L103)
  [site.ja.json](../../assets/data/site.ja.json#L103)

- 查看第二个源码按钮与语言切换时的定位保留。
  [main.js](../../assets/js/main.js#L460)

- 查看页面脚本缓存版本和源应用图标。
  [works.html](../../works.html#L23)
  [work-todo-pwa.png](../../assets/images/work-todo-pwa.png)
