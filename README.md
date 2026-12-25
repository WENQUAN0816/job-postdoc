# job-postdoc · 博后 + 教职 申请面板

Wen Quan 的求职申请总面板，把原来两个仓库合并成一个：

- 原 `WENQUAN0816/wenjobstatus`（马来西亚高校教职，7 条）
- 原 `WENQUAN0816/postdoc`（海外博后机会 72 条 + 申请附件包）

合并后共 **82 条**记录：教职 7 条、博后 75 条（含 2026-12-25 新投的 KFUPM 两个中心与 KAUST KGFP 记录）。

面板入口：https://wenquan0816.github.io/job-postdoc/

## 目录

| 路径 | 内容 |
|---|---|
| `index.html` | 统一面板（教职 + 博后双表，可筛状态 / 地区 / 优先级，点击行展开详情） |
| `data/jobs.json` | 合并后的数据（`records[]`，字段见下） |
| `attachments/` | 申请材料：通用 CV、博后版 CV、代表作选、KFUPM 两套（CBM / JRC-AI）、Hiroshima IDEC 全套 |
| `research-profile.html` | 原 postdoc 研究简介页 |
| `Wen_Quan_Postdoc_CV.pdf` / `selected_publications_USM_Medical_Sciences.pdf` / `photo.png` | 研究简介页引用的静态文件 |

## 数据字段（data/jobs.json）

- `id`：FAC-xx（教职）/ 原编号如 APAC-01（博后）/ KFUPM-01、KAUST-01（新增）
- `track`：`faculty` | `postdoc`
- `institution` / `unit` / `role` / `country` / `region` / `url`
- `status`：`已投递 · 未回复` | `未投递`
- `applied_date` / `priority` / `fit` / `note` / `next_step`
- `recorded`：原面板里的状态文字（保留以便回查）

## 口径说明

- 状态按 2026-12-25 用户口径：原面板上所有已投记录一律记 **已投递 · 未回复**，原状态文字保留在 `recorded` 字段。
- 公开面板只放机构、中心/导师、岗位、地区、状态、链接与脱敏摘要；不放证件、密码、私人邮箱与内部备注。

## 更新方法

改 `data/jobs.json` 后直接 push，GitHub Pages 自动重建（静态页，无构建步骤）。

## 旧仓库状态（已归档，未删除）

以下仓库已合并进本仓库，页面保留但不再更新；因 `gh` token 缺 `delete_repo` 权限，暂未删除：

- `WENQUAN0816/wenjobstatus` — 教职面板（7 条，已并入本仓库）
- `WENQUAN0816/postdoc` — 博后机会看板（72 条，已并入本仓库；研究简介页已迁为 `research-profile.html`）
- `WENQUAN0816/csphd` — 原 CS PhD 申请材料（不再维护）

本机备份：`C:\Users\Administrator\hermes_work\backup_repos_20261225\`

## License

MIT
