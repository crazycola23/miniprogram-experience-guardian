---
name: miniprogram-experience-guardian
description: 微信原生小程序和 uni-app 的 mp-weixin 端体验守卫。开发相关页面、组件与交互时静默应用规则，评审时按证据检查安全区、异步布局、权限和页面栈。uni-app 的 H5 交给 Web 守卫。
---

# 微信小程序体验守卫

实现时按当前用户的任务选择信息和操作。评审时，布局偏好可作建议；认定缺陷须写清受影响的用户、触发条件与后果。涉及筛选、浮层操作，查[平台规则 M-A2、M-A4](references/mini-invariants.md)；同组按钮、分段切换和双操作空态，查[成组操作 M-A6](references/mini-invariants.md#成组操作)。新建或润色任务页时，默认让导航标题后直接出现记录或操作；新增文字先查[文案出现的时机（M-A5）](references/mini-invariants.md#任务页文案)。

按[目标路由](references/guardian-routing.md)确认受改动影响的包和构建目标。命中微信小程序时使用 `MINIPROGRAM`；按源代码选[微信原生 WX_NATIVE](references/adapter-wx-native.md) 或 [uni-app UNIAPP](references/adapter-uniapp.md)。同仓的独立 Web 应用单独判定。

- **普通实现**　只把[平台规则](references/mini-invariants.md)中与本次改动相关的约束用于设计和代码，沿用任务原有交付格式。
- **常规代码评审**　沿用调用方已有格式。使用 Matt 双轴时，仓库规范归 Standards，工单承诺和差异额外改变的行为归 Spec。有改前、改后及用户影响证据，而两轴均无明文依据的，在 Standards 标为“已证实的体验回归”，写清影响。两轴各有依据时引用同一定位，分别写结论。
- **点名体验评审**　默认只读静态审查。沿受影响的用户操作追到源码分支和可观察后果，按[共同报告协议](references/guardian-contract.md)输出完整报告。用户要求修复时再动相应代码。

用户明确要求实测时，再读[运行验证](references/optional-runtime.md)选择覆盖该行为的验证方法。
