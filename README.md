# book-sources

温言自用的红笺墨语（Legado 格式）漫画源 / 书源，集中存放。以后新增的漫画源、书源都放进这个仓库。

## 导入方法

在红笺墨语里用单个文件的 raw 直链导入：

```
https://raw.githubusercontent.com/dialen2/book-sources/main/<文件名>
```

## 源清单

| 源名 | 站点 | 文件 | 状态 |
|---|---|---|---|
| 绅士漫画新 | wnacg（wn10.cfd） | 绅士漫画新-红笺漫画源.json | ✅ 真机确认可用（2026-11-29，v9） |
| E-Hentai | e-hentai.org | E-Hentai-红笺漫画源.json | ✅ 真机确认可用（v3.3 分组章节，2026-11-29） |
| ExHentai | exhentai.org | ExHentai-红笺漫画源.json | ⚠️ 需在红笺填自己的里站 Cookie 才能用 |
| nhentai | nhentai.net | nhentai-红笺漫画源.json | ⚠️ 站点活、规则在，Cloudflare 待真机验 |
| nhentai镜像 | nhentai.xxx | nhentai镜像-红笺漫画源.json | 🔧 v3.1 章节址去自引用（2026-11-29）：v3 真机目录为空（章节址=书籍址被红笺滤掉），章节址改详情址+?page=1（站方忽略该参数，归一化 diff 零结构差异）；沙盒复验目录 1 章、经章节址正文提取 10 图与裸址一致、首图全解，真机待确认；正文为缩略图，长画廊暂前 10 页 |

<!-- 新增源往上表加行：源名 / 站点 / 文件名 / 状态（真机确认可用 / 待真机验） -->
