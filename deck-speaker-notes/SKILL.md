---
name: deck-speaker-notes
description: 生成带口播备注的 HTML 幻灯片。当用户需要做 PPT、生成幻灯片、做演示文稿、录制用 PPT、口播 PPT、录制视频用的演示页时使用。即使用户只说"做几页 PPT"或"帮我生成一个演示文稿"，只要上下文涉及幻灯片或演示，都应该触发此技能。
---

# 带口播备注的幻灯片生成器

为视频录制场景生成 HTML 幻灯片：每页上方是可编辑的口播备注，下方是 16:9 正文画面。

## 工作流程

1. 理解用户的文案内容，规划每页幻灯片的主题
2. 复制 `assets/template.html` 到项目根目录
3. 替换模板中的 `{{SLIDE_TITLE}}`、`{{SLIDE_CONTENT}}`、`{{NOTES}}` 等占位符
4. 根据内容选择合适的布局模式（三列卡片 / 两列对比 / 单列正文）
5. 确保所有动画类名正确，口播文案填入对应 textarea

## 布局结构（不可变）

```
┌──────────────────────────────────┐
│  口播备注 · 第 X 页  [可编辑，自动保存] │  ← textarea, 每页独立
├──────────────────────────────────┤
│                                  │
│       16:9 幻灯片正文区域         │  ← 录制画面
│       (aspect-ratio: 16/9)       │
│                                  │
├──────────────────────────────────┤
│       ← 1 / 3 →   ← → 键盘       │  ← 导航条
└──────────────────────────────────┘
```

三段式垂直 flex 布局，互不重叠，整体页面不滚动（overflow: hidden）。

## 视觉系统（严格遵守）

### 配色

```css
--bg:      oklch(98% 0.004 240);
--surface: oklch(100% 0 0);
--fg:      oklch(20% 0.02 240);
--muted:   oklch(50% 0.018 240);
--border:  oklch(90% 0.006 240);
--accent:  oklch(56% 0.12 170);
--accent-soft: color-mix(in oklch, var(--accent) 12%, transparent);
```

浅色底、青色点缀，整体亲和、轻松，适合教程/入门类内容。

### 字体

```css
--font-display: 'Söhne', 'Avenir Next', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
--font-body:    -apple-system, BlinkMacSystemFont, 'SF Pro Text', system-ui, sans-serif;
--font-mono:    ui-monospace, 'JetBrains Mono', 'SF Mono', Menlo, monospace;
```

### 形状

**全部直角**：`border-radius: 0` 用于所有元素（文本框、幻灯片卡片、按钮、标签等）。边框统一 `1px solid`，无阴影或极轻阴影。

### 字号（使用 container query 单位）

- 小标题 eyebrow：`clamp(15px, 1.6cqw, 24px)`，display 字体，粗体 700，accent 色
- 主标题：`clamp(26px, 3.5cqw, 52px)`，display 字体，`letter-spacing: -0.02em`
- 副标题：`clamp(22px, 2.8cqw, 40px)`
- 正文：`clamp(13px, 1.1cqw, 17px)`，muted 色
- 卡片标题：`clamp(14px, 1.3cqw, 20px)`
- 卡片正文：`clamp(11px, 0.9cqw, 14px)`
- 列表项：`clamp(11px, 0.9cqw, 14px)`，前导圆点 5-6px accent 色
- 页码数字：`clamp(26px, 3cqw, 44px)`，display 字体，accent 色

## 口播备注功能（必须实现）

参照模板中的 JS 实现：

- 每页独立 textarea，自动保存到 localStorage（key: `deck-notes-{pageIndex}`）
- 切换页面时自动加载对应页的口播文案
- textarea 支持自由编辑，输入即自动保存
- 顶部标签格式：`口播备注 · 第 X 页` + 提示文字"可直接编辑，自动保存"
- 页面标签用 accent 色小徽章突出当前页码

## 幻灯片内容布局模式

### 模式 A：三列卡片（适合"理由/优势/功能"）

```html
<div class="reasons-grid">
  <div class="reason-card reveal reveal-d2">
    <div class="reason-num">01</div>
    <h3>卡片标题</h3>
    <p>卡片描述文字。</p>
  </div>
  <!-- 第二列 reveal-d3，第三列 reveal-d4 -->
</div>
```

### 模式 B：两列对比（适合"区别/对比/关系"）

```html
<div class="compare-grid">
  <div class="compare-box reveal reveal-d2">
    <h3>左侧标题</h3>
    <ul><li>列表项</li></ul>
  </div>
  <div class="compare-box reveal reveal-d2">
    <h3>右侧标题</h3>
    <ul><li>列表项</li></ul>
  </div>
</div>
<div class="shared-bar reveal reveal-d3">
  <span class="tag">标签</span> 总结文字
</div>
```

### 模式 C：单列正文（适合"标题+正文"的简单页）

直接用 h1/h2 + p.lead 即可，不需要额外 grid。

### 重点标签

```html
<span class="price-tag">百万 token 仅需 ¥6</span>
```

accent-soft 背景 + accent 色文字，直角小标签。

## 动画规则

逐条淡入 + 上滑：

```css
.reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.5s ease, transform 0.5s ease; }
.reveal-d1 { transition-delay: 0.08s; }
.reveal-d2 { transition-delay: 0.45s; }
.reveal-d3 { transition-delay: 0.8s; }
.reveal-d4 { transition-delay: 1.15s; }
```

每页切换时通过 display none/flex 切换 + 强制回流重新触发动画。参照模板中的 `showSlide()` 函数。

## 导航规则

- 键盘 ← → 翻页，Space/PageDown 下一页，PageUp 上一页
- 点击幻灯片左 30% 区域上一页，右 70% 下一页
- 底部 ← → 按钮翻页
- 页码显示：`当前页 / 总页数`（等宽数字 tabular-nums）
- 进度条（顶部细线，accent 色）
- 每次打开从第 1 页开始，不 persist 位置

## 内容原则

- 全部中文
- 不用 emoji 图标
- 不用渐变背景
- 不用圆角
- 不用 Inter / Roboto 做 display 字体
- 所有 HTML/CSS/JS 内联在一个文件中
- 输出文件命名：有意义的英文名（如 `claude-code-starter-deck.html`）

## 参考资源

- `assets/template.html` — 完整骨架模板，复制后填充内容
- 每个 `<section class="slide">` 是一页，`data-slide="N"` 从 0 开始
- 每页的口播文案写在 `<textarea>` 的 `data-notes-for="N"` 属性对应的数组中
