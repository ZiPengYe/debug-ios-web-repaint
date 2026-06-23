# iOS Safari 文本渲染异常最终分析报告

## 1. 结论摘要

本问题可归类为 Safari 或 WebKit 在特定更新时序下的局部重绘异常。

核心触发链为：
1. 同一异步任务中批量更新列表文本。
2. 同一任务中触发上方区域高度变化。
3. 页面存在可滚动容器。

在该链路下，Safari 会出现以下两种等价症状：
1. 文本横向切半或半新半旧。
2. 部分文本视觉上不刷新。

这两种症状本质一致，都是失效区域计算与绘制提交不完整导致的可见结果差异。

补充结论：更正后证据显示该问题在多台不同机型 Safari 上均可复现，系统版本影响更显著；机型因素暂未被当前样本单独证实为决定性变量。

## 2. 最小复现与关键证据

基于最终样本 [index.html](index.html) 可定位的关键证据：

1. 上方区域高度变化。
- 初始高度: [index.html](index.html#L24)
- 变化后高度: [index.html](index.html#L36)
- 触发语句: [index.html](index.html#L132)

2. 文本批量异步更新。
- 异步入口: [index.html](index.html#L120)
- 文本写入: [index.html](index.html#L122)

3. 可滚动容器存在。
- overflow-y: auto: [index.html](index.html#L44)

4. 分帧实验可规避。
- requestAnimationFrame 分帧注释位: [index.html](index.html#L130)

5. 强制重绘实验。
- tryRepaint 定义: [index.html](index.html#L108)
- display none: [index.html](index.html#L114)
- 读取 offsetHeight: [index.html](index.html#L115)
- display 还原: [index.html](index.html#L116)

## 3. 设备结果矩阵

0. iPhone12, iOS 16, Safari。
- 原始触发链无法复现。
- 不需要额外重绘即可稳定正常渲染。

1. iPhone12, iOS 18.5, Safari。
- 原始触发链可复现。
- display none + 读取 offsetHeight + display 还原后，通常仍需用户点击后才完全恢复。

2. iPhone13 mini, iOS 18.7.8, Safari。
- 原始触发链可复现。
- display none + 读取 offsetHeight + display 还原为必要且有效操作。

3. iPhone13, iOS 26.5, Safari。
- 原始触发链可复现。
- display none + 读取 offsetHeight + display 还原为必要且有效操作。

4. iPhone16 Pro, iOS 26.5, Safari。
- 原始触发链可复现，且为 100% 复现。
- display none + 读取 offsetHeight + display 还原为必要且有效操作。

5. iPhone Chrome。
- 你的实测为无法复现。
- 该结果不否定 WebKit 关联，说明宿主应用集成路径或提交节奏存在差异。

6. 远程协助测试校验。
- 曾出现一次“iPhone16 Pro, iOS 26.5 不复现”的记录，后确认是使用 Chrome 打开页面导致。
- 改为 Safari 后可复现，故已修正为 Safari 100% 可复现。

阶段性判断：
1. 在 iPhone12 上，iOS 16 不复现而 iOS 18.5 可复现，系统版本因素成立。
2. 在 iOS 26.5 下，iPhone13 与 iPhone16 Pro 均可复现，当前样本未显示“同版本下机型导致可复现性分化”。
3. 目前更稳妥的判断是“系统版本主导，机型可能影响表现细节(如兜底策略效果强弱)”。

## 4. 归因与排除

高置信度归因：
1. Safari 或 WebKit 的局部重绘失效区域在特定时序下计算不完整。
2. 缺陷与布局尺寸变化和文本更新同任务提交强相关。

已排除或降级因素：
1. Vue 机制。原生 HTML 样本同样复现。
2. button 元素。移除后仍复现。
3. flex-wrap。移除后仍复现。
4. 小数 rem。更接近表现放大因子，不是根因。

## 5. 最终工程建议

优先级 1，主方案：
1. 将 top 高度变化放到下一帧执行，与文本更新分帧提交。
2. 该方案在现有实验中最稳定，且与根因直接对齐。

优先级 2，Safari 兜底：
1. 在 Safari 下保留 tryRepaint 作为 fallback。
2. 必须包含 display 切换和 offsetHeight 读取，单独任一项效果不足。

优先级 3，监控与灰度：
1. 增加机型或系统版本维度开关。
2. 对 iPhone12 这类设备保留额外交互触发兜底策略。

## 6. 对外提报建议

建议向 WebKit 或 Apple 提交时使用以下要点：
1. 同一异步任务中执行文本批量更新和兄弟块高度变化时，可稳定复现文本局部不重绘。
2. 分帧后现象消失。
3. display none 加 offsetHeight 再恢复 display 的策略在不同设备和系统版本有效性不同。
4. 该差异说明缺陷与渲染提交时序和平台实现细节相关。

## 7. 最终判定

该问题应按 Safari 或 WebKit 渲染缺陷处理，业务侧可通过分帧更新作为主修复，通过 display 加 offsetHeight 作为 Safari 兜底。

补充：`display + offsetHeight` 兜底应按系统版本优先分层启用，并保留机型维度观察项，不应假设对所有设备都必要或都有效。

---

报告生成时间：2026-06-23
