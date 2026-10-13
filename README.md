# write-cn-tech

用于撰写、改写和审核中文技术文档的智能体技能，支持 Markdown、MDX 和 HTML。它按读者的知识背景组织概念与论证，检查术语、方法说明和图文关系，并在同一任务中完成审核、修订与复核。

## 适用范围

适合技术说明、研究报告、原理讲解和方案比较。技能按文档用途选择段落、条目、表格和图示，不要求统一目录。审核涉及事实依据、适用条件和读者理解；有判断或实施目标时，再加入受众视角的质询。

用户指定只写初稿或只审核时，按指定阶段交付。涉及安全、合规等要求的文字修改，应保留原有事实、条件与责任边界。

## 安装与使用

本仓库根目录就是技能目录，`SKILL.md` 和 `references/` 需一并保留。将完整目录放入智能体支持的技能路径，并以 `write-cn-tech` 命名。

例如，安装到当前项目的技能目录：

```sh
git clone https://github.com/Xaffle/write-cn-tech.git .agents/skills/write-cn-tech
```

目标目录已存在时，先检查其中内容，再选择其他安装位置。

调用示例：

```text
使用 $write-cn-tech 改写这份技术设计说明。读者具备一般软件工程背景，
但不了解本文的专门概念。保留现有结论和接口名称，完成审核、修订与复核。
```

## 文件说明

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口、写作流程与验收要求 |
| [references/system-diagrams.md](references/system-diagrams.md) | 选图、图文组织、SVG 嵌入与显示检查 |
| [references/independent-review.md](references/independent-review.md) | 独立审核的分工、上下文隔离与复核 |
| [references/audience-adversarial-review.md](references/audience-adversarial-review.md) | 受众角色、任务与针对性质询 |

简单说明由主智能体自行审核。复杂文档按技能中的触发条件使用独立审核者；子智能体或预览工具不可用时，需说明实际检查范围及未满足项。
