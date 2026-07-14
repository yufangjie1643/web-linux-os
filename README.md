# Web Linux OS

一个基于 Web 的 Linux 桌面操作系统模拟器，在浏览器中运行完整的桌面环境，包含窗口管理器、文件系统、开始菜单、任务栏以及 20+ 个可交互应用。

![Web Linux OS](public/wallpaper-frost.jpg)

## 在线体验

```bash
npm run dev
```

## 技术栈

- **React 19** + **TypeScript**
- **Vite 7** 构建工具
- **Tailwind CSS 3.4** 样式
- **shadcn/ui** 组件库
- **Zustand** 状态管理
- **Framer Motion** 动画
- **Lucide React** 图标

## 功能特性

- 🖥️ 完整的 Linux 风格桌面：启动引导 (GRUB)、登录界面、桌面、任务栏
- 🪟 窗口管理器：多窗口、最小化、最大化、关闭、拖拽
- 📂 模拟文件系统：文件管理器、路径导航、文件操作
- 🎮 多款内置小游戏：扫雷、贪吃蛇、俄罗斯方块、2048、数独、国际象棋、纸牌、记忆游戏等
- 🛠️ 实用工具：终端、计算器、日历、时钟、便签、密码生成器、二维码生成器、单位转换器等
- ⚙️ 设置面板：外观、显示、网络、声音、用户配置

## 已包含应用

| 类别 | 应用 |
|------|------|
| 系统 | 文件管理器、任务管理器、终端、设置 |
| 办公 | 文本编辑器、日历、时钟、便签 |
| 工具 | 计算器、密码生成器、单位转换器、二维码生成器、字体查看器、归档管理器 |
| 游戏 | 扫雷、贪吃蛇、俄罗斯方块、2048、数独、国际象棋、记忆匹配、纸牌、井字棋、乒乓、Pong |

## 快速开始

### 环境要求

- Node.js >= 20
- npm 或 pnpm

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产构建

```bash
npm run preview
```

## 项目结构

```
app/
├── public/              # 静态资源（壁纸、头像等）
├── src/
│   ├── apps/            # 各个桌面应用组件
│   ├── components/      # 系统组件（桌面、窗口、任务栏等）
│   ├── components/ui/   # shadcn/ui 基础组件
│   ├── stores/          # Zustand 状态管理
│   ├── App.tsx          # 根组件
│   └── main.tsx         # 入口文件
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## 键盘快捷键

- `Meta`（Windows / Command 键）：打开/关闭开始菜单

## 开发计划

详见 [PLAN.md](./PLAN.md)。

## License

MIT
