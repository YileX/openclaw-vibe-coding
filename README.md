# 🐍 贪吃蛇游戏

经典的贪吃蛇游戏，使用 HTML5 Canvas 和 JavaScript 开发。

## 🎮 游戏特性

- 经典的贪吃蛇玩法
- 流畅的动画效果
- 渐变色彩和发光效果
- 响应式设计，支持移动端
- 方向键或 WASD 控制
- 触屏控制（移动设备）

## 🚀 快速开始

### 方法 1：直接打开

直接在浏览器中打开 `index.html` 文件即可开始游戏。

### 方法 2：使用本地服务器

```bash
# 使用 Python
python3 -m http.server 8000

# 使用 Node.js
npx serve .

# 使用 PHP
php -S localhost:8000
```

然后访问 `http://localhost:8000`

## 🎯 游戏说明

- **控制**: 使用方向键 (↑ ↓ ← →) 或 WASD 键控制蛇的移动方向
- **目标**: 吃掉红色食物，蛇会变长
- **得分**: 每个食物得 10 分
- **结束条件**: 
  - 撞到墙壁
  - 撞到自己的身体

## 📁 文件结构

```
snake_game/
├── index.html    # 游戏主文件（包含 HTML、CSS、JavaScript）
└── README.md     # 说明文档
```

## 🛠️ 技术栈

- HTML5 Canvas
- Vanilla JavaScript (无依赖)
- CSS3 (渐变、动画、响应式)

## 📱 兼容性

- 现代浏览器 (Chrome, Firefox, Safari, Edge)
- 移动设备 (iOS Safari, Android Chrome)
- 触屏设备支持

## 🎨 游戏截图

游戏采用像素风格设计：
- 蛇身：绿色渐变，带有眼睛
- 食物：红色发光圆点
- 背景：深色网格

## 📝 许可证

MIT License

---

**享受游戏！** 🎮
