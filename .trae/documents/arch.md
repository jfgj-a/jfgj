
## 1. 架构设计

```mermaid
graph TB
    subgraph "Frontend"
        A["React App"]
        B["Game Canvas"]
        C["UI Components"]
        D["Game Logic"]
    end
    
    A --&gt; B
    A --&gt; C
    A --&gt; D
```

## 2. 技术描述
- **前端**: React@18 + TypeScript + TailwindCSS + Vite
- **初始化工具**: vite-init
- **后端**: 无（纯前端应用）
- **数据库**: 使用 localStorage 存储最高分
- **状态管理**: React useState/useEffect 钩子

## 3. 路由定义
| 路由 | 用途 |
|-------|---------|
| / | 游戏主页面 |

## 4. 核心模块说明

### 4.1 游戏状态管理
使用 React useState 管理以下状态：
- 蛇的位置数组
- 食物位置
- 游戏方向
- 游戏状态（开始/暂停/结束）
- 分数
- 最高分

### 4.2 游戏逻辑
- 碰撞检测：墙壁碰撞、自身碰撞
- 食物生成：随机位置生成，不与蛇身重叠
- 蛇身移动：数组操作实现
- 键盘事件监听：方向键控制

### 4.3 组件结构
```
src/
├── components/
│   ├── GameBoard.tsx      # 游戏画布组件
│   ├── ScoreBoard.tsx     # 分数显示组件
│   ├── Controls.tsx       # 控制按钮组件
│   └── GameOver.tsx       # 游戏结束界面
├── hooks/
│   └── useGame.ts         # 游戏逻辑自定义钩子
├── utils/
│   └── constants.ts       # 游戏常量定义
└── pages/
    └── Home.tsx           # 主页面
```
