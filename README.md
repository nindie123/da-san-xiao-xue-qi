# 大三小学期项目集

大三小学期期间完成的项目集合，涵盖数据可视化大屏和小游戏开发。

## 项目列表

### 1. RuyiBigScreen - 如意数据大屏

教学型数据可视化大屏项目，基于 Vue 3 + TypeScript + ECharts 构建。

- **技术栈**：Vue 3, Vite, TypeScript, ECharts, Pinia, MSW, Vitest, Playwright
- **特点**：纯前端 mock 数据、模拟实时刷新、暖阳金橙主题、适配 1920×1080 大屏
- **目录**：[RuyiBigScreen](./RuyiBigScreen/)
- **启动方式**：
  ```bash
  cd RuyiBigScreen
  npm install
  npm run dev -- --host 127.0.0.1 --port 10001
  ```

### 2. SnakeGame - 贪吃蛇

经典贪吃蛇小游戏，单 HTML 文件，纯前端实现。

- **技术栈**：原生 HTML + CSS + JavaScript (Canvas)
- **特点**：暖色主题、渐变蛇身、最高分本地存储、触屏滑动支持
- **目录**：[SnakeGame](./SnakeGame/)
- **启动方式**：直接用浏览器打开 `SnakeGame/index.html`

## 环境要求

- Node.js >= 18（RuyiBigScreen 需要）
- 现代浏览器（Chrome / Edge / Firefox）

## 目录结构

```
大三小学期/
├── README.md                  # 本文件
├── RuyiBigScreen/             # 如意数据大屏项目
│   ├── src/
│   ├── scripts/
│   └── ...
└── SnakeGame/                 # 贪吃蛇游戏
    └── index.html
```
