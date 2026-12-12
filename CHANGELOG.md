# Changelog

## 0.5.0 — 2026-12-13

适配 DeepSeek Harness 0.3.0-rc.1（在 0.3.0-rc.1 上实际启动验证）。最低支持版本写进 `package.json` 的 `engines.dsh`（`^0.3.0-rc.1`），DSH 0.2.x 不再支持，旧版请用 0.4.1。

- 带 launch token 的入口地址改走 `webserver/entry-url` 事件收集：DSH 0.3 的 `connection` 服务不再暴露 `authenticatedUrl`，旧直调只在旧版上保留为回退。桌面端「浏览器打开」入口在新版上恢复。
- 移除启动时写死 provider/model 的真实 LLM 探针调用（每次启动都会向硬编码路由发一次生成请求）；翻译通道仍按现有候选路由逻辑工作。
- LLM 流式调用参数改用正确字段名 `maxTokens`（旧写法 `maxOutputTokens` 一直被忽略）；推理增量按类型跳过，不再只靠块状态判断。
- `/hackertube/api/tools` 诊断接口改用新版工具注册表的 `getAll()` 查询。
- 测试依赖升级到 React 19.3.1（与 DSH 0.3 客户端运行时一致），`client-render` 测试适配 React 19 的 `act()` 语义；CI 矩阵改为 Node 24（DSH 0.3 宿主下限）。

## 0.4.1

工具参数改成合法 JSON Schema，修复严格上游 400。

## 0.4.0

电视模式：沉浸式播放、方向键换台、自动连播、内嵌受限视频自动跳台。
