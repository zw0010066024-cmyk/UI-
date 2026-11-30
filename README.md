# UI设计工作流

本仓库保存「UI设计工作流」Skill 源码，以及项目需求、设计规范、页面扩展与 Unity 交付的资料模板。

> 资料库用于保存设计上下文和交付依据；Figma 保存可编辑设计稿。每个真实项目独立维护 design.md，参考案例只提供方法与结构。

## 从这里开始

| 我要做什么 | 入口 |
| --- | --- |
| 查看 Skill 源码 | [UI设计工作流](skills/ui-design-workflow/SKILL.md) |
| 了解流程与分工 | [工作流与分工](guidelines/workflow-and-roles.md) |
| 查看 Unity 交付准则 | [Figma → Unity 准则](guidelines/unity-figma-spec.md) |
| 开始一个新项目 | [项目初始化说明](projects/README.md) |
| 查看项目模板 | [项目总览模板](templates/project-template/project-overview.md) |
| 让 Gemini 协助整理项目 | [中文提示词](prompts/gemini-project-setup.md) |
| 查看参考材料的使用边界 | [参考说明](examples/README.md) |

## 安装并调用 Skill

本仓库现在包含可安装的 [UI设计工作流 Skill](skills/ui-design-workflow/SKILL.md)。项目资料目录用于保存上下文；安装后的 Skill 负责指导 AI 按流程执行任务。

安装到 Codex（私有仓库需要终端已有访问权限）：

```bash
npx --yes skills@latest add zw0010066024-cmyk/UI- --skill ui-design-workflow --global --agent codex --yes
```

也可以在已下载的仓库根目录从本地源码安装：

```bash
npx --yes skills@latest add ./skills/ui-design-workflow --global --agent codex --yes
```

安装后，用中文发出任务，例如：

> 使用 $ui-design-workflow，读取这个项目的需求和核心页面，先整理页面清单；风格确认后提取设计规范，再扩展剩余页面。

技能包内包含完整流程、项目上下文规则、团队 Unity 准则及五份项目模板，可在已提供材料和可用工具的范围内独立使用。Figma 或 GitHub 的读写仍取决于实际连接权限。

## 工作流程

整理需求 → 设计核心页面 → 设计师确认风格 → 提取 design.md、组件与变量 → 试扩展 1–2 页 → 扩展剩余页面 → Unity 设计侧检查 → 交付与进度记录。

核心页面由设计师主导。AI 在已确认的规则内整理、扩展和检查；已有确认不需要每次重新询问。

## 我的项目

当前尚未初始化真实项目。创建后在此添加入口：

| 项目 | 当前阶段 | 项目入口 | 最近更新 |
| --- | --- | --- | --- |
| 待新建 | 尚未开始 | 待填写 | 待填写 |

## 日常使用

- 开始项目：“从模板初始化 projects/项目标识，先整理我提供的需求与 Figma 链接。”
- 提取规范：“从已确认的核心页面提取本项目 design.md，数值写明来源，不确定项单独列出。”
- 扩展页面：“先读取本项目规范和设计决定，扩展一个代表页面，检查后再继续。”
- 交付检查：“按团队 Unity 准则检查指定交付 Frame，列出问题和节点；只检查时不修改源稿。”
- 继续工作：“读取本项目最近交接，告诉我当前阶段和下一步，接着完成已授权的工作。”

## 资料如何更新

需求与页面状态写进 pages-and-requirements.md；设计决定与原因写进 decisions-log.md；每次收尾更新 handoff-log.md。只有实际保存后才报告已记录，只有实际验证后才报告通过。

本工作台的目录方案和五份项目模板由 Gemini 协助起草，并根据已确认的流程与团队准则复核整理。它不默认采用参考项目的配色、字体或尺寸。
