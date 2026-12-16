# Design Style Library 设计风格库

收集图片设计风格、界面图、提示词与参考照片，由 Muse 维护，仓库主人负责查看。

## 结构

- `styles/<风格名>/design.md` — 每个风格一份说明文档，配 `images/` 界面图/示例图
- `prompts/` — 好用的提示词收藏
- `photos/` — 参考照片

## 风格索引

| 风格 | 类型 | 来源 | 文档 |
|---|---|---|---|
| Chloe_Lai 海报提示词风格（18 组风格、83 张示例图） | 照片转海报 AI 提示词 | Threads @lch1776244 公开帖 | [design.md](styles/chloe-lai-poster/design.md) |

## design.md 模板

每个风格文档固定包含：风格名称、来源出处、适用场景、配色、字体、构图版式、关键提示词、示例图、避坑注意事项。模板见 [TEMPLATE.md](TEMPLATE.md)。

## 维护约定

- 新增风格：建 `styles/<slug>/`，写 design.md，放 images/，更新本索引
- 引用他人公开作品时保留出处链接；商用前需确认授权或改写到自有表达
- 提交信息格式：`add: <风格名>` / `update: <内容>` / `docs: <说明>`
