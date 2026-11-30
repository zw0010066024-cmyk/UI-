# UI设计工作流

在 Codex 调用 `$ui-design-workflow`，从当前项目的需求或 Figma 核心页开始。GitHub 保存需求、规范、设计决定和交接记录，Figma 保存可编辑设计稿。

## 直接开始

| 当前任务 | 可以直接发给 Codex |
| --- | --- |
| 刚收到需求 | 使用 `$ui-design-workflow`，按仓库模板为【项目名】建档。这是需求和 Figma 链接【粘贴链接】。先整理页面清单，标出适合先做的核心页面。 |
| 已确认核心页 | 使用 `$ui-design-workflow`，以【Figma 节点链接】为已确认核心页，提取这次项目的 `design.md`。为关键数值保留来源，列出待确认项。 |
| 要扩展页面 | 使用 `$ui-design-workflow`，读取本项目规范，先扩展【页面名】供我审阅，回传可编辑画板链接和待确认项。 |
| 要交付 Unity | 使用 `$ui-design-workflow`，按团队准则检查【交付画板链接】。列出节点、问题和处理建议。 |
| 接着上次做 | 使用 `$ui-design-workflow`，读取【项目名】的最新交接记录，接着处理下一步。 |

全新项目只需先提供项目名和已掌握的资料。核心页面由设计师确认后用于扩展。每个项目维护自己的 `design.md`。

## 安装 Skill

安装到 Codex。直接从私有仓库安装时，终端需有仓库访问权限。

```bash
npx --yes skills@latest add zw0010066024-cmyk/UI- --skill ui-design-workflow --global --agent codex --yes
```

如果已经下载仓库，也可以在仓库根目录安装。

```bash
npx --yes skills@latest add ./skills/ui-design-workflow --global --agent codex --yes
```

技能包包含流程、规则和项目模板。Figma 与 GitHub 的读写取决于当前连接权限。

## 工作台入口

| 我要做什么 | 入口 |
| --- | --- |
| 查看 Skill 源码 | [UI设计工作流](skills/ui-design-workflow/SKILL.md) |
| 开始一个新项目 | [项目初始化说明](projects/README.md) |
| 查看项目模板 | [项目总览模板](templates/project-template/project-overview.md) |
| 查看首批试稿与审核步骤 | [工作流与分工](guidelines/workflow-and-roles.md#试稿与审核) |
| 核对 Unity 命名和结构 | [Figma → Unity 准则](guidelines/unity-figma-spec.md) |
| 让 Gemini 协助整理项目 | [Gemini 提示词](prompts/gemini-project-setup.md) |
| 查看参考资料的使用边界 | [参考说明](examples/README.md) |

## 我的项目

| 项目 | 当前阶段 | 项目入口 | 最近更新 |
| --- | --- | --- | --- |
| 待新建 | 尚未开始 | 待填写 | 待填写 |
