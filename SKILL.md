---
name: ppt-html
description: 根据脚本生成 PPT 风格的 HTML 演示文稿（黑底/紫标题/黄强调/Apple风格）
author: Lonely Root Three
version: 1.0
tags: ["html", "ppt", "slides", "presentation"]
trigger: "生成PPT风格的HTML" 或 "生成HTML幻灯片" 或 "/ppt"
---

# PPT-HTML Skill

根据脚本生成 Apple/Notion 风格的 PPT 风格 HTML 演示文稿。

## 输入

用户提供脚本或内容描述，skill 将其转换为可滚动浏览的全屏幻灯片 HTML。

## 输出格式

生成的 HTML 包含以下特性：

- **配色方案**（默认）：
  - 背景：`#000`
  - 主文字：`#f5f5f7`
  - 标题：`#b98eff`（紫色）
  - 强调文字：`#ffc402`（黄色）
  - 卡片背景：`rgba(255,255,255,0.04)`
  - 边框：`rgba(255,255,255,0.08)`

- **字体**：Inter + Noto Sans SC（Google Fonts）

- **组件类型**：
  - `slide`：全屏幻灯片容器（100vh，scroll-snap）
  - `label`：顶部小标签（紫色 uppercase）
  - `headline`：大标题（clmap 实现响应式）
  - `body-text`：正文段落
  - `subhead`：副标题/灰色辅助文字
  - `card / card-row`：三列卡片组
  - `quote`：引用块（带装饰引号）
  - `emphasis-block`：强调区块（渐变背景）
  - `step-frame`：录屏占位框（第一步/第二步空帧用）
  - `kw-list / kw-tag`：关键词标签组
  - `divider`：分隔线

- **交互**：
  - scroll-snap 垂直滚动
  - 右侧 nav dots 导航
  - 顶部 progress bar
  - IntersectionObserver reveal 动画（淡入上移）
  - 紫色/黄色 glow 光晕装饰

## 生成规则

1. **分析脚本**：将内容拆分为逻辑 slides（每页一个主题）
2. **标签分类**：开场/困境/恶性循环/原理/误区/方法/工具/行动/结尾等
3. **高亮文字**：用 `<em>` 标记需要变黄色的关键词，用 `<strong>` 变紫色
4. **空帧保留**：当脚本提到"第一步""第二步"时，生成 step-frame 占位符
5. **响应式**：使用 clamp() 实现字体响应式，适配手机和桌面
6. **页码**：右下角显示 slide 编号

## 示例模板结构

```html
<!-- 幻灯片结构 -->
<section class="slide" id="s01">
  <div class="glow glow-purple" style="..."></div>
  <div class="reveal">
    <div class="label">开场</div>
    <h1 class="headline">标题<span class="purple">紫色</span></h1>
    <div class="divider"></div>
  </div>
  <span class="slide-num">01</span>
</section>

<!-- 卡片组 -->
<div class="card-row">
  <div class="card">
    <div class="card-icon">🎯</div>
    <div class="card-title">标题</div>
    <div class="card-desc">描述</div>
  </div>
</div>

<!-- 强调块 -->
<div class="emphasis-block">
  <div class="eb-text">内容<em>高亮</em>内容</div>
</div>

<!-- 录屏空帧 -->
<div class="step-frame">
  <span class="step-badge">第一步</span>
  <div class="placeholder-icon">🎬</div>
  <div class="placeholder-text">此处插入录屏</div>
</div>
```

## 使用方式

用户调用 skill 时提供脚本内容，例如：

```
/ppt 生成一个关于"深度工作"主题的演示文稿...
```

Skill 将输出完整的 HTML 文件内容，用户可直接保存为 .html 文件在浏览器中打开。

## CSS 变量可定制项

```css
:root {
  --bg: #000;           /* 背景色 */
  --white: #f5f5f7;     /* 主文字色 */
  --gray: #71717a;      /* 次要文字 */
  --purple: #b98eff;    /* 标题色 */
  --yellow: #ffc402;    /* 强调色 */
}
```

如需更换配色，用户只需修改这些 CSS 变量即可全局换色。