# 盛洁 · 游戏作品集

个人游戏策划作品集网站，展示 4 款独立游戏（可游玩 Demo + 策划文档）。

## 游戏列表

| 游戏 | 类型 | 技术栈 | 状态 |
|------|------|--------|------|
| [零点末班车](./games/last-train.html) | 叙事策略 | Unity | Windows 试玩 0.6.0 |
| [借来的席位](./games/borrowed-seat.html) | 卡牌叙事策略 | Unity | Windows 试玩 0.4.1 |
| [废土快递](./games/wasteland.html) | Roguelike 经营 | Electron | 📐 策划文档 |
| [蟹化进化2](./games/crab-evolution.html) | 生态进化动作 Roguelite | Unity 2D | Windows 试玩 1.0.5 |

## 本地运行

### 方式一：Python（推荐）
```bash
cd portfolio
python -m http.server 8080
# 访问 http://localhost:8080
```

### 方式二：VS Code Live Server
在 VS Code 中安装 Live Server 扩展，右键 `index.html` → Open with Live Server

### 方式三：Node.js
```bash
npx serve .
```

## 部署到 GitHub Pages

1. 在 GitHub 创建新仓库 `portfolio`
2. 上传本目录所有文件
3. Settings → Pages → Source: Deploy from a branch → main → Save
4. 等待 2 分钟后访问 `https://[username].github.io/portfolio/`

## 架构说明

```
portfolio/
├── index.html          # 作品集首页
├── styles/
│   └── main.css        # 全局样式
└── games/
    ├── last-train.html      # 零点末班车（Windows 试玩 + 策划案）
    ├── borrowed-seat.html   # 借来的席位（Windows 试玩 + 策划拆解）
    ├── wasteland.html      # 废土快递（策划文档）
    └── crab-evolution.html # 蟹化进化2（Unity 试玩与设计）
```

## 游戏托管

各游戏源码托管在独立仓库：
- 零点末班车提供 [Windows 试玩包](./assets/last-train/last-train-windows-0.6.0.zip) 和 [策划案](./games/last-train-design.html)。
- 借来的席位提供 [Windows 试玩包](./assets/borrowed-seat/BorrowedSeat-Windows-0.4.1.zip) 和 [交割决策拆解](./games/borrowed-seat.html#case-study)。
- 废土快递: https://github.com/shengjie2022/wasteland-express
- 蟹化进化2: https://github.com/shengjie2022/everything-is-crab/releases/tag/v1.0.5-demo

---
盛洁 · 深圳技术大学 · 计算机科学与技术 · 2025 年本科毕业
联系方式: sj200403272021@163.com
