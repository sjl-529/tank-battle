# 🎮 坦克大战 - Tank Battle

经典坦克大战游戏的 HTML5 重制版，使用 Canvas 和原生 JavaScript 构建。

![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ 游戏特色

- 🕹️ **经典玩法** — 还原经典坦克大战核心玩法
- 🤖 **智能 AI** — 敌方坦克具有追踪和攻击 AI
- 🧱 **多种地形** — 砖墙（可摧毁）、钢墙（不可摧毁）、水域、树林
- 🏆 **关卡系统** — 难度递增的多个关卡
- 💥 **粒子特效** — 爆炸、碎片等视觉效果
- 🔊 **音效系统** — 使用 Web Audio API 的即时音效
- 📱 **移动支持** — 触屏设备也能玩
- 🛡️ **护盾机制** — 重生后短暂无敌

## 🎯 操作方式

| 按键 | 功能 |
|------|------|
| `W` `A` `S` `D` | 移动坦克 |
| `空格` | 发射子弹 |
| `P` | 暂停/继续 |
| 方向键 | 也可用于移动 |

## 🎮 游戏规则

1. **保护基地** — 基地被摧毁则游戏结束
2. **消灭敌人** — 消灭每关的所有敌方坦克
3. **生存下来** — 你有 3 条命，珍惜使用

### 敌方坦克类型

| 类型 | 颜色 | 特点 | 分值 |
|------|------|------|------|
| 普通型 | 红色 | 标准速度和生命值 | 100 |
| 快速型 | 亮红 | 移动速度更快 | 200 |
| 重甲型 | 灰色 | 3 点生命值 | 300 |

## 🚀 开始游戏

直接用浏览器打开 `index.html` 即可开始游戏：

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tank-battle.git

# 打开游戏
cd tank-battle
open index.html  # macOS
# 或 xdg-open index.html (Linux) / start index.html (Windows)
```

也可以直接访问 GitHub Pages 在线游玩。

## 🛠️ 技术栈

- **HTML5 Canvas** — 游戏渲染
- **原生 JavaScript** — 无框架依赖
- **Web Audio API** — 音效生成
- **CSS3** — UI 样式和动画

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（HTML + CSS + JS 一体化）
├── README.md     # 项目说明文档
└── LICENSE       # MIT 开源许可证
```

## 📄 许可证

本项目基于 [MIT 许可证](LICENSE) 开源。

---

⭐ 如果喜欢这个项目，请给一颗 Star 支持！
