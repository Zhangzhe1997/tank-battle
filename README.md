# 🎮 坦克大战 (Tank Battle)

经典 FC 红白机风格坦克大战网页版，使用纯 HTML5 Canvas + JavaScript 实现。

## 🎯 游戏特色

- 🎨 **经典像素风格** — 还原经典 Battle City 游戏体验
- 🗺️ **多关卡设计** — 3 个精心设计的地图关卡
- 🤖 **敌方 AI** — 敌人会移动、寻路、射击
- 💥 **特效系统** — 粒子爆炸、屏幕震动
- 🔊 **音效反馈** — Web Audio API 模拟射击和爆炸音效
- 🧱 **多种地形** — 砖墙（可破坏）、钢铁（不可破坏）、水域（不可通行）

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| `↑` `↓` `←` `→` 或 `WASD` | 移动坦克 |
| `空格键` | 发射炮弹 |
| `P` | 暂停 / 继续 |
| `R` | 重新开始 |

## 🚀 快速开始

直接在浏览器中打开 `index.html` 即可游玩！

```bash
# 或使用任意 HTTP 服务器
npx serve .
# 或
python -m http.server 8080
```

## 📂 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas — 游戏渲染
- 原生 JavaScript — 游戏逻辑
- Web Audio API — 音效系统

## 📋 游戏规则

1. 控制坦克消灭所有敌方坦克即可通关
2. 保护右下角的🦅基地，被击中则游戏结束
3. 每关消灭 20 辆敌方坦克
4. 玩家有 3 条命，被敌人子弹击中损失一条命
5. 通关所有关卡即可获胜！

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
