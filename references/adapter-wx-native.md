# 微信原生适配器 · WX_NATIVE

1. 按目标源码与构建配置定位小程序根。若 `project.config.json` 指定了 `miniprogramRoot`，按该路径核对。读 `app.json` 中实际注册的页面、分包与 TabBar。自定义构建目录或同仓示例要回溯至实际维护的源文件。
2. 布局顺序从页面 WXML、公共壳、组件 WXSS 追到页面配置。区分 `navigationStyle: "custom"` 和系统导航、`tabBar.custom` 和系统底栏。在组件样式隔离时，确认命中的选择器确实作用于该节点。
3. 沿实际生命周期（如 `App.onLaunch`、页面 `onLoad` / `onShow`）追到数据来源，涉及鉴权或请求时核对调用时机。页面依赖异步初始化时，查如何等待或订阅就绪信号。仅凭 `onLaunch` 声明 `async` 不能推断首屏已经等待。列表返回可用共享模型、`eventChannel` 或重新拉取。
4. 有 TabBar 时按 `tabBar.list` 识别 Tab 目标。跳 Tab 可用 `wx.switchTab`，普通页面可用 `wx.navigateTo`。对自定义返回，再看 `getCurrentPages()` 长度为 1 时的出口。检查 `setData` 时追踪数据实际变化的字段及调用频率。
