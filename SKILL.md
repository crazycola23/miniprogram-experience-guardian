---
name: miniprogram-experience-guardian
description: 微信原生小程序和 uni-app mp-weixin 的界面设计、开发与评审，含信息难找、入口不清等问题。默认应用小程序视觉品质、项目基准与退化检查。支持「记为设计基准」「全量审查」「全量检查」「视觉验收」「视觉验收并修复」「用户任务模拟」「全量验收」，无需点名。H5 交给 Web 守卫。
---

# 微信小程序体验守卫

先按[目标路由](references/guardian-routing.md)确认包和端。微信端按源代码选[原生](references/adapter-wx-native.md)或 [uni-app](references/adapter-uniapp.md) 适配器。H5 交给 Web 守卫。跨端分别判断。

**MUST** 为业务、权限、正确性和明确任务约束。**SHOULD** 为允许合理例外的设计默认值。**MAY** 为可选实现。功能与取值依据需求、代码和配置确定。示例不增加要求，明确要求但未实现的能力仍须检查。评审将审美偏好列为建议，认定缺陷须说明谁在什么条件下受到什么影响。

## 日常工作静默按需应用

- 新建页面、调整入口名称、分组或默认折叠状态，或用户反馈「找不到」「不知道点哪里」时，沿受影响路径检查[信息可寻性与入口可发现性](references/visual-craft.md#信息可寻性与入口可发现性)。
- 编写或审查界面文案时，按[信息克制与状态真实性](references/visual-craft.md#信息克制与状态真实性)核对状态、占位和提示。
- 只改错字就核对原文、位置和状态，按原任务交付即可。局部修复保持原范围，从[平台规则](references/mini-invariants.md)只选相关项。按钮与入口按 M-C5 查实际去向或操作结果，涉及写入时核对是否生效。等待、返回或误触看 M-B1、M-B4、M-D4。「都改」或「完全复用」查[同类入口](references/mini-invariants.md#同类入口与指定参照)。卡顿按[问题时段](references/optional-runtime.md#卡顿与掉帧)选证据。
- 界面设计和开发先读[项目基准](references/design-baseline.md)，改已有页面或组件核对受影响的调用方与改前改后差异。新建页面、重设计、润色或调整层级默认应用[视觉设计品质](references/visual-craft.md)。任务型页面与 `impeccable` 配合时用 `Operate`。
- 开发和常规评审沿用原格式。点名体验评审按[报告协议](references/guardian-contract.md)只读交付，明确要清单时逐项答复。已有适用的项目原生验收约定时按约定执行，用户指定仅静态时遵从。

## 用户直接要求时

- **记为设计基准**　按[写入边界](references/design-baseline.md#明确记住时才写)只更新目标项目的设计文档。
- **全量审查**（也可说「全量检查」）　默认静态只读，按[逐项答复](references/guardian-contract.md#逐项答复)输出全部规则清单、[对象覆盖](references/coverage.md)和结论。限定页面或角色只缩小对象范围。
- **视觉验收**　按[验收与模拟](references/acceptance.md)采集并查看实际截图。「视觉验收并修复」再按要求修改并同条件复验。
- **用户任务模拟**　默认按[用户目标](references/acceptance.md#用户任务模拟)静态推演，明确要求实测时记录实际操作。
- **全量验收**　全量静态审查加[视觉验收与关键流程实测](references/acceptance.md)。验收默认只读，缺少证据明确列出。
