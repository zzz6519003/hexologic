# 六角逻辑 Hexologic 网页复刻版

纯前端 HTML / CSS / SVG / JavaScript 实现的 **Hexologic（六角逻辑）** 益智游戏复刻版。

灵感来自 MythicOwl 的同名游戏，仅供学习与娱乐使用。

---

## 目录

- [项目简介](#项目简介)
- [功能特点](#功能特点)
- [项目架构](#项目架构)
- [目录结构](#目录结构)
- [本地运行](#本地运行)
- [构建与部署](#构建与部署)
- [游戏规则](#游戏规则)
- [如何添加新关卡](#如何添加新关卡)
- [技术细节](#技术细节)
- [致谢](#致谢)

---

## 项目简介

本项目使用纯网页技术复刻了 Hexologic 的核心玩法：

- 在六边形格子中放置 1 / 2 / 3 个点
- 使每条直线上的点数之和等于边缘显示的目标数字
- 包含固定格子（不可修改）与多关卡设计

同时提供两种使用方式：

1. **纯前端游戏**（`hexologic-game/`）：零依赖，直接打开即可游玩
2. **Hexo 站点**（`hexologic-site/`）：可用于博客化展示，并一键部署到 GitHub Pages

---

## 功能特点

- 纯前端实现，无框架、无构建步骤（游戏本体）
- 使用 SVG 绘制六边形网格，支持轴向坐标系
- 7 个精心设计的渐进式关卡
- 点击循环放置点数（空 → 1 → 2 → 3 → 空）
- 实时正确性检查与通关提示
- 固定格子（灰色）不可修改
- 响应式布局，适配桌面与移动端
- 支持通过 Hexo 部署到 GitHub Pages

---

## 项目架构

### 技术栈

| 部分 | 技术 |
|------|------|
| 游戏核心 | HTML5 + CSS3 + SVG + Vanilla JavaScript |
| 坐标系 | 轴向坐标（Axial Coordinates, q / r） |
| 站点框架 | Hexo |
| 部署 | hexo-deployer-git + GitHub Pages |

### 核心数据模型

每个关卡由以下结构定义：

```js
{
  name: "关卡名称",
  cells: [
    { q: 0, r: 0 },                    // 可编辑格子
    { q: 1, r: 0, fixed: 2 }           // 固定格子（值为 2）
  ],
  lines: [
    {
      cells: [0, 1, 2],                // 参与该线的格子索引
      target: 6,                       // 目标点数和
      label: { q: 3, r: 0, offset: 0.8 } // 标签显示位置
    }
  ]
}
```

### 渲染流程

1. 根据关卡 `cells` 计算每个六边形的像素位置（`axialToPixel`）
2. 使用 SVG `<polygon>` 绘制六边形
3. 根据当前值在六边形内部绘制对应数量的圆点
4. 绘制每条线的目标数字标签
5. 用户点击非固定格子时循环更新值并重新渲染
6. 检查所有 `lines` 是否满足 `sum === target`，全部满足则通关

---

## 目录结构

```
.
├── README.md                          # 项目文档（本文件）
├── hexologic-game/                    # 纯前端游戏（推荐本地直接游玩）
│   └── index.html                     # 单文件游戏
├── hexologic-site/                    # Hexo 站点
│   ├── _config.yml                    # Hexo 配置（已配置 GitHub Pages）
│   ├── package.json
│   ├── source/
│   │   ├── index.md                   # 站点首页
│   │   └── hexologic/
│   │       └── index.html             # 嵌入的游戏
│   └── themes/
└── hexologic-hexo/                    # 早期实验目录（可忽略）
```

---

## 本地运行

### 方式一：纯前端游戏（推荐）

```bash
cd hexologic-game
python3 -m http.server 8080
```

浏览器访问：`http://localhost:8080`

也可以直接用浏览器打开 `hexologic-game/index.html`。

### 方式二：Hexo 开发服务器

```bash
cd hexologic-site
npm install
npm run server
```

浏览器访问：`http://localhost:4000`

游戏路径：`http://localhost:4000/hexologic/`

---

## 构建与部署

### 部署到 GitHub Pages（Hexo）

1. 确保已登录 GitHub，并拥有推送权限。

2. 安装部署插件（若未安装）：

   ```bash
   cd hexologic-site
   npm install hexo-deployer-git --save
   ```

3. 检查 `_config.yml` 中的配置：

   ```yaml
   url: https://zzz6519003.github.io/hexologic
   root: /hexologic/

   deploy:
     type: git
     repo: https://github.com/zzz6519003/hexologic.git
     branch: gh-pages
   ```

4. 生成并部署：

   ```bash
   hexo clean
   hexo generate
   hexo deploy
   ```

部署成功后，访问：

- 站点首页：`https://zzz6519003.github.io/hexologic/`
- 游戏页面：`https://zzz6519003.github.io/hexologic/hexologic/`

> 注意：首次部署后 GitHub Pages 可能需要几分钟生效。请在仓库 Settings → Pages 中确认 Source 为 `gh-pages` 分支。

### 仅部署纯前端游戏

你也可以把 `hexologic-game/` 目录内容直接推送到 `gh-pages` 或 `main` 分支根目录，使用 GitHub Pages 的静态文件托管（无需 Hexo）。

---

## 游戏规则

1. 点击空的六边形，循环放置点数：
   - 空 → 1 点 → 2 点 → 3 点 → 空
2. 灰色格子为**固定值**，不可修改。
3. 每条直线上所有格子的点数之和必须等于该线边缘显示的目标数字。
4. 当所有线条都满足条件时，关卡通关。
5. 可随时点击「重置本关」重新开始当前关卡。

---

## 如何添加新关卡

在 `hexologic-game/index.html` 中找到 `LEVELS` 数组，按以下格式追加：

```js
{
  name: "新关卡",
  cells: [
    { q: 0, r: 0 },
    { q: 1, r: 0, fixed: 1 },
    // ...
  ],
  lines: [
    { cells: [0, 1], target: 4, label: { q: 2, r: 0, offset: 0.7 } },
    // ...
  ]
}
```

保存后刷新页面即可看到新关卡。

---

## 技术细节

- **坐标系**：使用轴向坐标（q, r），转换公式：
  - `x = size * 1.5 * q`
  - `y = size * √3 * (r + q / 2)`
- **点的绘制**：根据当前值（1/2/3）在六边形内部按固定偏移绘制白色圆点。
- **正确性判断**：遍历每条 line，累加对应 cells 的当前值，与 target 比较。
- **样式**：使用 CSS 变量 + 渐变背景 + 毛玻璃效果，保持清新可爱风格。

---

## 致谢

- 灵感来源：[MythicOwl - Hexologic](https://mythicowl.com/)
- 本项目为非官方复刻，仅用于技术学习与个人娱乐。

---

**作者**：Snowmanzzz (zzz6519003)  
**仓库**：https://github.com/zzz6519003/hexologic
