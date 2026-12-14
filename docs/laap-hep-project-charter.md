# HEP Streaming Compiler：项目职责与技术路线

## 1. 项目使命
HEP 是 LAAP 的生成式界面编译器与 UI 交付基础设施。它把 Agent/模型输出的结构化 UI 意图增量解析为受约束、可验证、可流式渲染的界面操作，使 UI 从一次性文本生成转变为可组合、可更新、可测试的应用界面资产。

## 2. 职责范围
- 定义 HEP Stream Spec、组件 catalog、props schema、事件与数据绑定协议。
- 提供增量 parser、容错 flush、lint、compiler、RenderOps 和运行时。
- 管理设计 token、无障碍规则、布局约束、主题和可复用原子组件。
- 支持组件创建、局部 patch、删除、状态绑定、版本和错误恢复。
- 提供 React/Web 基础 runtime，并规划 Flutter、原生移动端和桌面宿主适配。
- 提供确定性编译、快照测试、视觉回归和性能基准。

## 3. 不负责什么
HEP 不负责理解用户长期目标、不负责 Agent 认知、不决定工具权限、不保存用户记忆、不承担应用市场和业务 API。NEXUS/LAAPer 输出 UI Intent/Spec；HEP 编译为 RenderOps；宿主应用负责授权、数据读写和业务动作。UI spec 中出现按钮不代表 HEP 获得执行按钮动作的权限。

## 4. 编译流水线
Intent/UI Spec → Incremental Parser → Schema Validation → Design & Accessibility Lint → Component Resolution → RenderOps → Host Runtime。编译器区分语法错误、schema 错误、设计警告、权限缺失和宿主不支持能力。对不完整 token 流必须可恢复；对未知组件安全降级或返回结构化错误，禁止把任意 HTML/JS 执行作为默认兜底。

## 5. 关键对象
ComponentManifest、ComponentSchema、DesignTokenSet、UIIntent、RenderOp、BindingSpec、ActionDescriptor、LintFinding、CompileDiagnostic、RuntimeCapability。每个组件声明版本、输入输出、无障碍标签、交互事件、宿主支持范围和安全等级。

## 6. 安全与隔离
默认采用声明式组件；禁止不受控 eval、内联脚本和任意网络资源。数据绑定遵循宿主提供的最小能力；敏感数据不写入渲染日志；动作通过宿主授权代理执行。组件 catalog 要有来源、许可证、版本和供应链扫描。

## 7. 路线图
P0 固化 HEP Spec v0.x、schema 与错误语义；P1 增加 parser/compiler conformance tests 和组件 manifest；P2 建立 React runtime、流式交互和状态同步；P3 接入 LAAP-mobile-team 与 Design 工作台；P4 实现跨宿主适配、组件市场、签名包和第三方生态。

## 8. 验收指标
首帧时间、增量更新时间、编译吞吐、解析恢复率、schema 通过率、无障碍覆盖率、视觉回归差异、宿主兼容矩阵和安全 lint 漏报率。README 中已有的测试数量或语料规模应以 CI 实测为准，不应在本规划中扩大宣传。

## 9. 与 CSF 的关系
CSF 传递任务上下文和能力路由，不是 UI 渲染协议。NEXUS 可发起 ui.compose 能力请求，HEP 接收经过验证的 UI Intent 并返回 RenderOps/CompileResult；跨应用传递的是引用、状态和结果，而非把认知帧直接解释为界面代码。