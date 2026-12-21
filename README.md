# 🏝️ 英语学习岛 · English Learning Island

一个面向低龄儿童的英语学习冒险岛游戏。根据公众号文章《用 GPT-6.3 Astra 做了个 3D 英语学习岛》的描述复刻实现，**覆盖文章里的核心玩法闭环**：探索海岛 → 学英语赚积分 → 养宠物/装扮 → 玩小游戏 → 家长查看数据。

> 本项目为学习交流用的复刻实现，不依赖任何付费服务，全部功能离线可跑。

---

## 🌐 在线试玩

| 版本 | 说明 |
|---|---|
| **在线体验**（版本选择页） | https://english-island-game-01823.app.workbuddy.host/?sharecode=3CLI34SVBI |

打开后可选择 3D 立体版或 2D 等距版，两个版本共用同一套浏览器本地存档，进度互通。

---

## 🎮 两个版本

| 文件 | 渲染方式 | 特点 |
|---|---|---|
| `english-island.html` | Three.js 真 3D | 透视相机、光照阴影、海浪波动、可拖动旋转视角、几何体小人宠物 |
| `english-island-2d.html` | Canvas 等距视角 | 单文件轻量、加载快、低配设备友好 |
| `english-island-3d.src.html` | 3D 源码模板 | 可读源码（内联 Three.js 前的模板） |

两个版本都是**单文件自包含 HTML**，双击即可在浏览器打开，无需安装依赖。3D 版把 Three.js r149（UMD 版）内联进了 HTML，所以不依赖 CDN、可离线运行。

---

## ✨ 功能

- **🗺️ 海岛探索**：点击地面移动、点击建筑进入；3D 版支持拖动旋转视角
- **📚 英语学习**：人教版 PEP 三年级上册 6 个单元约 60 个单词，四种玩法
  - 看图选词
  - 听音选图（Web Speech API 朗读）
  - 单词拼写
  - 情景对话
- **🐾 宠物养成**：6 阶进化（🐶→🐱→🦊→🐼→🦁→🐉）、喂食升级、进化预览
- **🛍️ 装扮商城**：墨镜、蝴蝶结、皇冠、宇航头盔等皮肤
- **🎪 游乐场**：出海钓鱼、五子棋（带简易 AI）、飞行棋、单词翻翻乐
- **👨‍👩‍👧 家长中心**：今日新词/答题/时长、正确率、掌握词数、近 7 天记录

数据保存在浏览器 `localStorage`（key: `english_island_v1`），不上传服务器。

---

## 📸 截图

| 3D 主界面 | 2D 等距版 |
|---|---|
| ![3D 主界面](screenshots/01-3d-main.png) | ![2D 主界面](screenshots/02-2d-main.png) |

| 单元选择 | 看图选词答题 |
|---|---|
| ![单元选择](screenshots/03-study-units.png) | ![答题](screenshots/04-quiz-pic.png) |

| 宠物养成 | 游乐场 |
|---|---|
| ![宠物](screenshots/05-pet.png) | ![游乐场](screenshots/06-games.png) |

家长中心：

![家长中心](screenshots/07-parent.png)

---

## 🛠️ 技术实现

- **3D 版**：Three.js r149（UMD，内联）、PerspectiveCamera、Hemisphere/Directional/Ambient 光源、PCFSoft 阴影、CanvasTexture 精灵标签、Raycaster 点击拾取、顶点波动海面、相机平滑跟随
- **2D 版**：原生 Canvas 2D 等距投影（isometric）、深度排序、requestAnimationFrame 动画
- **共用**：原生 JS（无框架）、DOM 弹窗 UI、Web Speech API 语音、localStorage 持久化
- 3D 版把 three.min.js 内联进 HTML，通过 `english-island-3d.src.html` 模板 + 构建脚本生成最终文件

---

## 📄 许可

仅供学习交流。人教 PEP 单词内容用于教育目的，版权归原出版方所有。
