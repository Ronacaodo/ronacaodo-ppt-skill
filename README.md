# PPT-HTML Skill

根据脚本生成 Apple/Notion 风格的 PPT 风格 HTML 演示文稿。

## 功能特性

- **黑底配色**：背景 `#000`，标题紫色 `#b98eff`，强调黄色 `#ffc402`
- **全屏幻灯片**：scroll-snap 垂直滚动，右侧导航点
- **Apple 风格**：Inter + Noto Sans SC 字体，glow 光晕装饰
- **IntersectionObserver 动画**：淡入上移 reveal 效果
- **响应式**：clamp() 实现，适配手机和桌面

## 安装到 Claude Code

将 `SKILL.md` 复制到你的 Claude Code skills 目录：

```bash
# Claude Code skills 目录
~/.claude/skills/ppt-html/SKILL.md
```

macOS 路径：
```
/Users/YOUR_USERNAME/.claude/skills/ppt-html/SKILL.md
```

## 使用方式

在 Claude Code 中输入：

```
/ppt 生成一个关于"深度工作"主题的演示文稿...
```

或

```
生成PPT风格的HTML演示文稿，内容：...
```

## 自定义配色

修改 HTML 中的 CSS 变量即可全局换色：

```css
:root {
  --bg: #000;           /* 背景色 */
  --white: #f5f5f7;     /* 主文字色 */
  --gray: #71717a;      /* 次要文字 */
  --purple: #b98eff;    /* 标题色 */
  --yellow: #ffc402;    /* 强调色 */
}
```

## 输出

生成完整的 `.html` 文件，可直接在浏览器中打开。