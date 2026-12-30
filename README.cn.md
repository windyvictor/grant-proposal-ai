# grant-proposal-ai

[English](README.md) | 中文 · [Research Skillbox 总导航](https://github.com/windyvictor/research-skillbox)

课题与基金申请书的论证、修改与核对，覆盖国家自然科学基金、国家社科基金和省部级课题。

## 它做什么

- 理顺“科学问题—已有结果—缺口—研究内容—可行性”这条论证，再改文字
- 国自然部分按 2026 年改版后的提纲写，数学与优化方向的定理型项目有专门写法
- 按年度指南核对提纲、资格、限项、预算和申请代码
- 整理申请书中的 AI 使用声明

国自然规定不得使用由生成式人工智能直接生成的申请书。本技能以申请人自己的底稿为准，做诊断、提纲和逐段修改；没有底稿时交付提问和段落骨架。

## 文件

```text
grant-proposal-ai/
├── SKILL.md                         # 分资助方、AI 使用边界、交付要求
├── references/
│   ├── nsfc-writing.md              # 国自然：各部分写法与自查
│   ├── nsfc-rules-2026.md           # 国自然：2026 年度要求，每年更新
│   ├── proposal-writing-guide.md    # 国家社科：专著提炼与提示词
│   ├── research-plan-design.md      # 问题、方法、材料与验证的对应
│   └── current-call-check.md        # 其他资助方的要求核对
└── evals/                           # 维护时使用的测试案例，尚未实测
```

## 典型用法

> “我的面上项目全是定理证明，研究内容该怎么安排？”
> “检查这份立项依据，缺口写清楚了没有。”
> “申请书里的 AI 使用情况怎么声明？”

## 每年要做的更新

新一年的国自然指南发布后，新建 `nsfc-rules-年份.md`，逐项核对后替换 `SKILL.md`、`nsfc-writing.md` 和 `current-call-check.md` 中的文件名。

## 来源

| 来源 | 借鉴内容 |
|---|---|
| 国家自然科学基金委员会 2026 年度指南、申请规定、管理办法与问答 | 国自然部分的提纲、限项、预算和 AI 使用规定，链接见 `nsfc-rules-2026.md` |
| 赵鑫、宋义平、郭泽德《做好课题申报：AI 辅助申请书写作》，人民邮电出版社，2024 | 国家社科部分的写作要领与提示词模板 |
| 全国哲学社会科学工作办公室申报公告 | 社科活页与申报限制 |

本技能对上述材料作整理和改写，相关权利归原作者与出版方所有。如有异议，欢迎提 Issue。正式要求以当年官方文件和系统模板为准。

## 许可

本仓库采用 MIT 许可，引用的图书、公告和官方材料除外。

## 安装

```bash
git clone https://github.com/windyvictor/grant-proposal-ai.git
ln -s "$PWD/grant-proposal-ai" ~/.agents/skills/grant-proposal-ai
```

其他宿主请把仓库放入对应的 skills 目录。
