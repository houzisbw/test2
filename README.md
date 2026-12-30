# test2

React 初始化工程（Vite + React 18 + JavaScript），页面显示 `hello`。

## 环境要求

- Node.js >= 18
- npm >= 9

## 快速开始

```bash
npm install
npm run dev
```

启动后访问 http://localhost:5173 ，页面渲染 `hello`。

## 常用脚本

| 命令 | 说明 |
| --- | --- |
| `npm run dev` | 启动本地开发服务器 |
| `npm run build` | 生产构建，输出到 `dist/` |
| `npm run preview` | 本地预览生产构建 |

## 工程结构

```
├── index.html          # Vite 入口 HTML
├── package.json        # 依赖与脚本
├── vite.config.js      # Vite 配置（@vitejs/plugin-react）
└── src/
    ├── main.jsx        # React 挂载入口
    ├── App.jsx         # 页面组件，渲染 hello
    ├── App.css         # 页面样式
    └── index.css       # 全局样式
```
