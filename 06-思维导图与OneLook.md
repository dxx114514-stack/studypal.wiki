> 最后更新：2026-11-15 / 适用版本 0.1.0

# 06 思维导图与 OneLook

本项目不直接复用 OneLook 的编辑器，而是复用了**Markdown 大纲 → 树 → SVG 布局**这条数据链路，并针对 OneLook 的导入实现做了格式适配。

相关代码：

- 解析：`../main/core/markdown-tree/parse.ts`
- 序列化：`../main/core/markdown-tree/serialize.ts`
- 布局：`../main/core/markdown-tree/layout.ts`
- 页面：`../main/renderer/src/views/MindMapView.vue`
- 画布：`../main/renderer/src/components/MindMapCanvas.vue`
- OneLook 参考实现：`../tmp/onelook/src/services/export.ts`

## 双格式解析规则

`parseMarkdownToTree` 同时支持两种写法，且允许混用：

### 标题式

```markdown
# 根节点
## 一级分支
### 二级分支
```

- 标题层级映射为节点深度：`#` 为第 0 层，`##` 为第 1 层，以此类推，最多识别 6 级标题。
- 标题会重置「列表基准缩进」。

### 两空格缩进列表式

```markdown
# 根节点
  - 一级分支
    - 二级分支
```

- 每 2 个空格算一层，Tab 会先展开成 2 个空格。
- 第一条列表项决定了基准缩进，其后的缩进都相对基准计算。
- 相对缩进 = `max(0, 当前缩进层数 - 基准缩进层数)`。
- 如果前面出现过标题，列表项深度 = `标题深度 + 1 + 相对缩进`；否则直接等于相对缩进。

### 混用规则

| 场景 | 结果 |
| --- | --- |
| 标题后接列表 | 列表以该标题为父级，按缩进继续向下分层 |
| 列表后接标题 | 标题深度生效，栈会弹出深度不小于该标题的节点，新的标题成为其父级的子节点 |
| 两个同级标题之间夹列表 | 后一个标题不会成为前一列表项的子节点，而是重新按标题层级挂载 |
| 列表缩进回退 | 通过栈回溯找到最近的浅层父节点 |

### 其他处理

- 自动剥离包裹整段内容的 ```` ``` ```` 或 `~~~` 代码围栏。
- 围栏内部的代码行不参与解析。
- 跳过空行、引用行（`>`）、HTML 注释、分隔线（`---` / `***` / `___`）。
- 纯文本行也会成为节点：有标题时为 `标题深度 + 1`，否则为第 0 层。
- 根节点处理：
  - 没有任何节点时，使用 `rootTitle` 或「思维导图」作为兜底；
  - 只有一个根节点时，直接提升它为根；
  - 有多个顶层节点时，创建一个虚拟根，标题为 `rootTitle`。
- 最终会重新规范化每层 `depth`，保证根为 0。

## OneLook 上游的导入事实

参考实现位于 `../tmp/onelook/src/services/export.ts`。

### 导出：`nodeToMarkdown`

```text
level 0：'# ' + 节点文本
level > 0：'  '.repeat(level) + '- ' + 节点文本
```

也就是说，OneLook 导出的 Markdown 是「根用一级标题，其余全部用两空格递增的列表项」，第 1 层是 2 个空格，第 2 层是 4 个空格。

### 导入：`markdownToNode`

关键逻辑：

1. 逐行读取，空行与 `>` 引用行跳过；
2. `level = Math.floor(行首空格数 / 2)`；
3. 只有行首是 `# `、`- `、`* ` 时才去掉这两个字符；
4. 完全**不看标题的 `#` 数量**；
5. 用栈按 `level` 决定父子关系。

因此：

- `# 根节点` 的 level 为 0；
- `## 一级分支` 的 level 同样是 0，因为行首没有空格；
- 所有标题式分支都会变成同一层的兄弟节点，导入后表现为「平铺」；
- 若最终只有一个子节点，OneLook 会把该子节点提升为根；多节点时保留默认根「导入的导图」。

### 结论

| 输入 Markdown | 在 OneLook 中的效果 |
| --- | --- |
| StudyPal「导出标题版 .md」 | 多级标题都被当作第 0 层，导图平铺 |
| StudyPal「导出 OneLook .md」 | 根为 `#`，子节点按 2 空格递增，层级正确 |
| OneLook 导出的 `.md` | 可被 StudyPal 正确解析为多层树 |

这就是为什么页面同时提供两个 Markdown 导出按钮。

## 导出格式

页面底部提供 5 个导出按钮，文件名前缀为当前标题（非法字符替换为 `_`）：

| 按钮 | 生成函数 | 默认文件名 | 内容 |
| --- | --- | --- | --- |
| 导出标题版 .md | `treeToHeadingMarkdown` | `<标题>-outline.md` | 前 6 层用 `#`，第 7 层起改用无序列表（从 0 空格开始，每深一层加 2 空格） |
| 导出 OneLook .md | `treeToOnelookMarkdown` | `<标题>-onelook.md` | 根用 `#`，其余用每层 2 空格的列表 |
| 导出 .json | `treeToJson` | `<标题>.json` | `MindNode` 树，含 `id / text / depth / children` |
| 导出 .svg | `serializeSvg` | `<标题>.svg` | 当前画布 SVG，补 `xmlns` 与 XML 声明 |
| 导出 .png | `svgToPngBase64` | `<标题>.png` | 2 倍分辨率、白色背景的位图 |

注意事项：

- JSON 是应用内部的树结构，不是 OneLook 的 `.olook` 文档格式。
- SVG / PNG 反映的是当前画布内容；节点文字过长会在画布上截断，导出图像同样截断。
- PNG 通过 Canvas 绘制 SVG 生成，依赖 `XMLSerializer` 与 `Image`，在 Electron、移动端 WebView 与现代浏览器中可用。

## Markdown 与 LaTeX 渲染

渲染逻辑在 `../main/renderer/src/services/markdown.ts`：

1. 先用正则把公式块替换为占位符，避免 marked 把 `$x_1$` 中的下划线解析成强调；
2. 交给 marked 解析 Markdown（启用 GFM 与换行）；
3. 再把占位符还原，用 KaTeX 渲染；
4. 原始 HTML 会被转义，链接会过滤 `javascript:`、`data:`、`vbscript:`。

支持的公式写法：

- 行内：`$...$` 或 `\(...\)`
- 独立公式：`$$...$$` 或 `\[...\]`
- KaTeX 使用 `throwOnError: false`，公式错误时不会中断整页渲染。

### 层级建议

- Prompt 默认建议不超过 4 层，画布在 4 层以内阅读体验最好。
- 标题式导出超过 6 层时会自动降级为无序列表，避免生成无意义的 7 级标题。
- OneLook 导出没有层数上限，但层数过深会导致上游布局横向过长。

### 当前限制

- 画布节点使用 SVG `<text>` 纯文本渲染，不解析 LaTeX；公式会以 `$...$` 源码显示。
- Markdown 预览 tab 才会用 KaTeX 渲染公式。
- 画布节点文本会按宽度截断，完整文本保存在 Markdown 源中。
- 不支持 OneLook 的 `.olook`、XMind、FreeMind、OPML 格式导入导出。

## 可复制的示例 Markdown

```markdown
# 二次函数
## 基本概念
- 一般式：$y = ax^2 + bx + c$
- 顶点式：$y = a(x-h)^2 + k$
- 交点式：$y = a(x-x_1)(x-x_2)$
## 图像性质
- 开口方向由 $a$ 决定
- 对称轴：$x = -\frac{b}{2a}$
- 顶点坐标：$(h, k)$
## 常见题型
- 求解析式
- 求最值
- 判断图像位置
- 与方程、不等式结合
```

这段内容也是页面初始示例与 `npm run example:tree` 的输入。将它直接粘贴到「Markdown」tab 即可看到 4 层以内的导图；如果要给 OneLook 使用，请点击「导出 OneLook .md」。

---

**相关页面**：[Home](Home) · [03-架构说明](03-架构说明) · [04-功能模块](04-功能模块) · [09-FAQ](09-FAQ) · [10-贡献与开源协议](10-贡献与开源协议)
