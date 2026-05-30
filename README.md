# teleprompter-deck

生成带口播备注的 HTML 幻灯片——专为视频录制场景设计。

<img width="2940" height="1838" alt="ScreenShot_2026-05-30_093406_604" src="https://github.com/user-attachments/assets/dddd57ff-d163-4510-8a98-aed48b937353" />

## 解决什么问题

做视频内容时需要对着 PPT 或演示页录口播，传统做法是 PPT 和口播稿分开管理，切来切去很麻烦。这个 Skill 把两者合在一个 HTML 文件里：上半部分是口播备注（可编辑），下半部分是 16:9 幻灯片画面，录屏的时候一目了然。

## 功能

- 三段式布局：口播备注 + 幻灯片画面 + 导航条，一页展示全部信息
- 三种内容布局：三列卡片、两列对比、单列正文
- 口播自动保存到浏览器 localStorage，关掉重开也不会丢
- 键盘导航（← → 翻页）、点击翻页、进度条
- 逐条淡入动画，内容逐次出现，适合录制节奏
- 零依赖，单个 HTML 文件，双击就能用

## 安装

```bash
npx skills add -g yan329689-bot/teleprompter-deck@teleprompter-deck
```

## 使用

安装后，在 Claude Code 中直接说"帮我做几页 PPT"或"生成一个演示文稿"，Skill 会自动触发。告诉 AI 你的文案内容，它会生成一个完整的 HTML 幻灯片文件。

生成后用浏览器打开 HTML 文件，口播备注在上方直接编辑，幻灯片画面在下方录制即可。

## 文件结构

```
teleprompter-deck/
├── SKILL.md                  # Skill 主文件（风格规则 + 使用说明）
├── assets/
│   └── template.html         # HTML 幻灯片骨架模板
└── references/
    └── layouts.md            # 布局速查（三种布局模式 + 动画参数）
```

## 适用场景

- 教程类视频录制（带口播的演示文稿）
- AI 工具教学、产品介绍等需要边讲边展示的内容
- 任何需要在录制时看着口播稿、同时展示画面的场景
