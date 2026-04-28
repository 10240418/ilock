# 需求文档到 Figma 的最佳实践工作流

> 本文档及本仓库所有 .md 文件中均不得使用 emoji。

## 结论

你的方向是对的，但有一个关键点要调整：

不要把 `HTML -> Figma JSON` 当成唯一主链路。

更稳的方式是：

`需求 Markdown -> UI Schema(JSON) -> HTML 预览`

`需求 Markdown -> UI Schema(JSON) -> Figma Import JSON -> Figma Plugin`

也就是：HTML 和 Figma 都从同一个中间层生成，而不是先有 HTML，再从 HTML 反推 Figma。

## 为什么不建议把 HTML 作为 Figma 的唯一来源

原因很直接：

- HTML/CSS 和 Figma Auto Layout 不是一一对应的。
- 浏览器布局有流式、绝对定位、CSS 特性差异，Figma 节点模型更偏设计对象树。
- 从 HTML 反推组件语义、变体、约束、设计 token，会丢信息。
- 想做高保真时，`div` 长得像按钮，不代表它真的是设计系统里的 `Button/Primary/Default`。

所以最稳的方案不是“HTML 映射 Figma”，而是“结构化 DSL 同时生成 HTML 和 Figma”。

## 推荐分层

### 1. 需求层：人可读 Markdown

职责：

- 给人看
- 能评审
- 能沉淀产品意图

要求：

- 固定标题
- 固定字段
- 固定表格
- 局部允许自然语言说明

建议模板直接使用：

- `docs/templates/ui-requirement-template.md`

### 2. 结构层：UI Schema

职责：

- 给程序读
- 作为唯一中间语义层
- 保证 HTML 和 Figma 输出一致

建议字段：

- `meta`
- `tokens`
- `components`
- `screens`
- `layout`
- `states`
- `actions`
- `bindings`

这个 schema 才是你真正的“固定特殊映射规则”。

## 3. 预览层：HTML

职责：

- 快速预览
- 给产品、前端、业务确认视觉和布局
- 便于本地调试和截图

要求：

- 只从 `ui-schema.json` 生成
- 不允许手改生成后的 HTML 作为最终来源
- 可附带组件标记和节点 id，便于调试

## 4. Figma 层：Import JSON

职责：

- 把结构化 UI 映射为 Figma 节点树
- 明确 Frame、Auto Layout、Text、Fill、Stroke、Component、Instance

建议 JSON 包含：

- `document`
- `pages`
- `frames`
- `nodes`
- `componentRefs`
- `styles`
- `variables`

示例可参考：

- `docs/examples/figma-ir.example.json`

## 5. 插件层：Figma Importer

职责：

- 读取 import JSON
- 用 Figma Plugin API 创建节点
- 复用组件和样式
- 输出可编辑画板

插件不应该写死某个页面长什么样。

插件应该做的是：

- 读取 JSON
- 校验 schema version
- 按 type 创建节点
- 应用 auto layout / text / fills / effects / component instance

## 最佳目录结构

```text
specs/
  admin-console-v1.md

generated/
  admin-console-v1/
    ui-schema.json
    index.html
    figma-import.json

plugins/
  figma-importer/

docs/
  design-to-figma-workflow.md
  templates/
    ui-requirement-template.md
  examples/
    figma-ir.example.json
```

## 你问的 AGENTS.md 应该怎么放

可以写，但不要把整套规则都堆进 `AGENTS.md`。

`AGENTS.md` 适合放：

- 这个仓库采用什么工作流
- 需求文档模板在哪里
- 哪个文件是 source of truth
- 生成顺序是什么
- 不能做什么

`AGENTS.md` 不适合放：

- 大量字段定义
- 很长的 DSL 规范
- 完整 JSON schema
- 插件实现细节
- 长篇提示词

原因：

- `AGENTS.md` 是入口约束，不是协议文档。
- 真正稳定的规则应该写成模板、schema、脚本和校验器。
- 否则最后会变成“提示词驱动项目”，而不是“工程驱动项目”。

## 最推荐的实现路线

### Phase 1：先冻结输入格式

先把 Markdown 模板固定下来，至少保证这些字段都有：

- 产品目标
- 平台信息
- 页面清单
- 页面结构
- 组件清单
- 视觉 token
- 交互状态
- 验收标准

### Phase 2：做 Markdown -> UI Schema 解析器

目标：

- 把 Markdown 解析为严格 JSON
- 缺字段就报错
- 非法组件类型就报错
- token 缺失就报错

### Phase 3：做 UI Schema -> HTML 生成器

目标：

- 生成本地预览页
- 给产品确认布局
- 给前端确认组件结构

### Phase 4：做 UI Schema -> Figma Import JSON 生成器

目标：

- 输出 Figma 可消费的节点描述
- 尽量保留组件语义、变体、token 引用

### Phase 5：做 Figma Plugin Importer

目标：

- 导入 JSON
- 生成 Page / Frame / Component / Instance
- 支持重复导入和增量更新

## 技术判断

如果你想做“最好”的实现，核心不是把提示词写得更长，而是把这三件事工程化：

1. 固定输入模板
2. 固定中间 schema
3. 固定导入协议

只要这三层稳定，Codex、脚本、插件、Figma 都会稳定。

如果这三层不稳定，`AGENTS.md` 写得再长，结果也会漂。

## 针对当前仓库的建议

当前仓库已经有：

- 一个需求文档：`docs/backend-api-requirements.md`
- 一个硬编码 Figma 插件：`tmp/figma-native-plugin-v2/code.js`

你下一步最应该做的不是继续写提示词，而是：

1. 新增一套 UI 需求模板
2. 从模板产出 `ui-schema.json`
3. 把现有插件改成“读取 JSON 导入 Figma”的通用插件

这才是可持续方案。
