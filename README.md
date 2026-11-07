# 西方政治思想史 · 思想标本馆

A single-file, offline, bilingual (zh/en) reader for the history of Western political thought — 36 chapters, 28 thinkers, 38 concepts, 423 traceable quotations, and a curated thought map for every thinker.

**Live:** <https://huayu-pro.github.io/political-thought-museum/>

## 里面有什么

- **28 位思想家的深档**：每人 40–78 张概念卡、20–30 条论证、8–32 条引文，另有分类体系、关键区分、学术争议与四重视角。
- **28 张思想图谱**：每位思想家一张分层图谱（3–5 层、8–16 个观念节点、12–24 条有类型的关联），附编者综述、阅读路径、关键论证与关键引文；节点可点击回到概念卡，可全屏缩放。
- **图谱馆**：`#/read/atlas`，28 张图谱缩略卡，按时代、档案层级与关键词筛选。
- **全站阅读层**：总论、36 章、38 个概念页、年表、原文库、研读室；另有谱系树、关系网、标本柜三个全屏视觉层。
- **七语界面**（中/英/德/法/意/西/俄），正文中英双语；人名、术语、书名与引文附母语原文。
- **完全离线**：所有数据、肖像、时代图与约 3MB 语料都内嵌在一个 HTML 文件中，无外部依赖。

## 使用

直接打开 <https://huayu-pro.github.io/political-thought-museum/>。页面使用 hash 路由，刷新任意深层页面都不会 404；数据在本地 `localStorage` 中保存书签、已读标记与批注。

## 构建与来源

部署的 `index.html` 是课程项目 `西方政治思想史·思想标本馆.html` 的副本，由 `.build/scripts/build_v3.py` 从分片数据组装而成。引文逐字回查（423/423）；肖像与时代图的作者、授权与来源列在页面页脚（colophon）。思想图谱为编者依据各人物页档案绘制的二次综合，在图谱块内标注「编者绘制」。

## 说明

本仓库是课程阅读本，供学习与研究使用。文中引文与图像的版权归原作者与授权方所有；引用时请回到页面所列的版本与出处。
