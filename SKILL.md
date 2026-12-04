---
name: miniprogram-experience-guardian
description: 微信原生小程序和 uni-app 的 mp-weixin 端体验守卫。开发和评审页面交互时，沿用户操作检查入口分工、加载与返回、等待期间的操作和误触恢复，兼顾安全区、权限及页面栈。uni-app 的 H5 交给 Web 守卫。
---

# 微信小程序体验守卫

改入口或按钮时，沿用户的操作前后各看一步。核对用户从哪里来、看到按钮时预期的结果，以及点击后实际到了哪页或写入了什么。需要等待或可能点错时，再查等待中还能做什么、事后从哪里恢复。局部问题在本次实现范围内修。若解决问题需要调整尚未约定的页面分工或业务规则，给出具体绕路或误操作的例子，让用户决定。

相邻入口与主操作看[平台规则](references/mini-invariants.md) M-C5，慢请求和页面闪动看 M-B1、M-B4，误操作看 M-D4。筛选与浮层看 M-A2、M-A4，同组按钮看[成组操作](references/mini-invariants.md#成组操作)。新建或润色任务页时，默认让导航标题后直接出现记录或操作。新增文字先查[文案出现的时机](references/mini-invariants.md#任务页文案)。评审时，布局偏好可作建议。认定缺陷须写清受影响的用户、触发条件与后果。

按[目标路由](references/guardian-routing.md)确认受改动影响的包和构建目标。命中微信小程序时使用 `MINIPROGRAM`；按源代码选[微信原生 WX_NATIVE](references/adapter-wx-native.md) 或 [uni-app UNIAPP](references/adapter-uniapp.md)。同仓的独立 Web 应用单独判定。

- **普通实现**　只把[平台规则](references/mini-invariants.md)中与本次改动相关的约束用于设计和代码，沿用任务原有交付格式。
- **常规代码评审**　沿用调用方已有格式。使用 Matt 双轴时，仓库规范归 Standards，工单承诺和差异额外改变的行为归 Spec。有改前、改后及用户影响证据，而两轴均无明文依据的，在 Standards 标为“已证实的体验回归”，写清影响。两轴各有依据时引用同一定位，分别写结论。
- **点名体验评审**　默认只读静态审查。沿受影响的用户操作追到源码分支和可观察后果，按[共同报告协议](references/guardian-contract.md)输出完整报告。用户要求修复时再动相应代码。

返回闪动、扫描阻塞或同一按钮在不同状态下效果不同时，按[运行验证](references/optional-runtime.md)选择能说明过程的证据。项目已有适用的原生验收约定，或用户要求实测时，主动验收相关路径。用户指定仅静态时按该范围交付。普通文案微调通常核对源码即可。
