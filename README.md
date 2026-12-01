# 📡 Daily arXiv Digest · 每日 arXiv 论文雷达

> 每天早上自动抓一遍 arXiv，按我关心的关键词（多模态推荐 / LLM 推荐 / 跨模态融合）排序，
> 生成一份中文日报提交回本仓库。全部跑在 GitHub Actions 上，零成本、不用开机。

[![Daily arXiv Digest](https://github.com/OWNER/REPO/actions/workflows/daily.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/daily.yml)

## 这是什么

一个「每天真的产出一点东西」的自动化工作流，而不是空提交刷绿格子。

- **抓取**：`arXiv API`，分类见 [`config.json`](config.json)
- **打分**：关键词加权（标题命中双倍），阈值过滤
- **产出**：`digests/YYYY-MM-DD.md` 中文日报 + 本文下方的索引表
- **提交**：每天北京时间 06:17 由 GitHub Actions 自动 commit & push

## 日报索引

<!-- DIGEST:START -->

| 日期 | 当日抓到 | 命中 |
| --- | ---: | ---: |
| [2026-12-01](digests/2026-12-01.md) | 1202 | 33 |
| [2026-11-30](digests/2026-11-30.md) | 0 | 0 |
| [2026-11-29](digests/2026-11-29.md) | 0 | 0 |
| [2026-11-28](digests/2026-11-28.md) | 116 | 4 |
| [2026-11-27](digests/2026-11-27.md) | 600 | 12 |
| [2026-11-26](digests/2026-11-26.md) | 598 | 12 |
| [2026-11-25](digests/2026-11-25.md) | 1011 | 25 |
| [2026-11-24](digests/2026-11-24.md) | 0 | 0 |
| [2026-11-23](digests/2026-11-23.md) | 0 | 0 |
| [2026-11-22](digests/2026-11-22.md) | 213 | 3 |
| [2026-11-21](digests/2026-11-21.md) | 475 | 11 |
| [2026-11-20](digests/2026-11-20.md) | 469 | 7 |
| [2026-11-19](digests/2026-11-19.md) | 463 | 21 |
| [2026-11-18](digests/2026-11-18.md) | 945 | 28 |
| [2026-11-17](digests/2026-11-17.md) | 285 | 9 |
| [2026-11-16](digests/2026-11-16.md) | 0 | 0 |
| [2026-11-15](digests/2026-11-15.md) | 0 | 0 |
| [2026-11-14](digests/2026-11-14.md) | 616 | 16 |
| [2026-11-13](digests/2026-11-13.md) | 0 | 0 |
| [2026-11-12](digests/2026-11-12.md) | 444 | 13 |
| [2026-11-11](digests/2026-11-11.md) | 926 | 34 |
| [2026-11-10](digests/2026-11-10.md) | 373 | 17 |
| [2026-11-09](digests/2026-11-09.md) | 0 | 0 |
| [2026-11-08](digests/2026-11-08.md) | 0 | 0 |
| [2026-11-07](digests/2026-11-07.md) | 444 | 15 |
| [2026-11-06](digests/2026-11-06.md) | 507 | 23 |
| [2026-11-05](digests/2026-11-05.md) | 474 | 20 |
| [2026-11-04](digests/2026-11-04.md) | 1099 | 35 |
| [2026-11-03](digests/2026-11-03.md) | 357 | 12 |
| [2026-11-02](digests/2026-11-02.md) | 0 | 0 |
| [2026-11-01](digests/2026-11-01.md) | 0 | 0 |
| [2026-10-31](digests/2026-10-31.md) | 734 | 28 |
| [2026-10-30](digests/2026-10-30.md) | 0 | 0 |
| [2026-10-29](digests/2026-10-29.md) | 459 | 25 |
| [2026-10-28](digests/2026-10-28.md) | 734 | 40 |
| [2026-10-27](digests/2026-10-27.md) | 386 | 20 |
| [2026-10-26](digests/2026-10-26.md) | 0 | 0 |
| [2026-10-25](digests/2026-10-25.md) | 117 | 10 |
| [2026-10-24](digests/2026-10-24.md) | 412 | 22 |
| [2026-10-23](digests/2026-10-23.md) | 467 | 14 |
| [2026-10-22](digests/2026-10-22.md) | 913 | 38 |
| [2026-10-21](digests/2026-10-21.md) | 1016 | 40 |
| [2026-10-20](digests/2026-10-20.md) | 454 | 16 |
| [2026-10-19](digests/2026-10-19.md) | 0 | 0 |
| [2026-10-18](digests/2026-10-18.md) | 0 | 0 |
| [2026-10-17](digests/2026-10-17.md) | 559 | 15 |
| [2026-10-16](digests/2026-10-16.md) | 557 | 11 |
| [2026-10-15](digests/2026-10-15.md) | 1551 | 40 |
| [2026-10-14](digests/2026-10-14.md) | 0 | 0 |
| [2026-10-13](digests/2026-10-13.md) | 360 | 11 |
| [2026-10-12](digests/2026-10-12.md) | 0 | 0 |
| [2026-10-11](digests/2026-10-11.md) | 0 | 0 |
| [2026-10-10](digests/2026-10-10.md) | 597 | 17 |
| [2026-10-09](digests/2026-10-09.md) | 598 | 13 |
| [2026-10-08](digests/2026-10-08.md) | 591 | 28 |
| [2026-10-07](digests/2026-10-07.md) | 1012 | 29 |
| [2026-10-06](digests/2026-10-06.md) | 486 | 11 |
| [2026-10-05](digests/2026-10-05.md) | 0 | 0 |
| [2026-10-04](digests/2026-10-04.md) | 0 | 0 |
| [2026-10-03](digests/2026-10-03.md) | 740 | 12 |
| [2026-10-02](digests/2026-10-02.md) | 873 | 31 |
| [2026-10-01](digests/2026-10-01.md) | 1586 | 39 |
| [2026-09-30](digests/2026-09-30.md) | 1751 | 37 |
| [2026-09-29](digests/2026-09-29.md) | 382 | 15 |
| [2026-09-28](digests/2026-09-28.md) | 0 | 0 |
| [2026-09-27](digests/2026-09-27.md) | 353 | 9 |
| [2026-09-26](digests/2026-09-26.md) | 465 | 23 |
| [2026-09-25](digests/2026-09-25.md) | 412 | 15 |
| [2026-09-24](digests/2026-09-24.md) | 586 | 15 |
| [2026-09-23](digests/2026-09-23.md) | 833 | 38 |
| [2026-09-22](digests/2026-09-22.md) | 303 | 11 |
| [2026-09-21](digests/2026-09-21.md) | 0 | 0 |
| [2026-09-20](digests/2026-09-20.md) | 0 | 0 |
| [2026-09-19](digests/2026-09-19.md) | 404 | 15 |
| [2026-09-18](digests/2026-09-18.md) | 458 | 15 |
| [2026-09-17](digests/2026-09-17.md) | 375 | 16 |
| [2026-09-16](digests/2026-09-16.md) | 738 | 29 |
| [2026-09-15](digests/2026-09-15.md) | 300 | 14 |
| [2026-09-14](digests/2026-09-14.md) | 300 | 14 |

<!-- DIGEST:END -->

（首次运行后这里会自动长出列表。）

## 怎么用

### 1. 想让雷达更懂你：改 `config.json`

```json
{
  "categories": ["cs.IR", "cs.CL", "cs.CV", "cs.MM", "cs.LG"],
  "window_days": 2,
  "min_score": 3,
  "keywords": { "multimodal recommendation": 6, "semantic id": 4 }
}
```

`keywords` 的 value 是权重，标题里命中会再翻倍。觉得某类论文太多/太少，就调 `min_score`
（调高 = 更挑），或直接调关键词权重。关键词支持 `*` 通配，例如 `"large language model*recommend"`。

### 2. 想立刻跑一遍：Actions → Daily arXiv Digest → Run workflow

### 3. 手动补跑历史：本地执行

```bash
python scripts/daily_digest.py     # 只依赖 Python 标准库
```

## 目录结构

```
├── .github/workflows/daily.yml   # 定时任务：生成 + 提交
├── config.json                   # 抓什么分类、认哪些关键词
├── scripts/daily_digest.py       # 纯标准库实现，零依赖
├── digests/                      # 每日日报（自动生成）
└── SETUP.md                      # 部署与排错说明
```

## 相关

- [`TideDra/zotero-arxiv-daily`](https://github.com/TideDra/zotero-arxiv-daily) — 同一思路，但按 Zotero 库做向量推荐、只发邮件
- [`gautamkrishnar/blog-post-workflow`](https://github.com/gautamkrishnar/blog-post-workflow) — RSS/博客自动更新 README
- [`anmol098/waka-readme-stats`](https://github.com/anmol098/waka-readme-stats) — WakaTime 真实编码时长统计
