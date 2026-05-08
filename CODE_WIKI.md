# Code Wiki - 3D Particle Christmas Tree

## 📋 项目概述

这是一个基于 Web 技术实现的交互式 3D 粒子圣诞树项目，集成了手势识别功能，允许用户通过摄像头手势控制圣诞树的动画效果。项目采用 Three.js 进行 3D 渲染，使用 MediaPipe Hands 实现实时手势识别，创造了一个浪漫的互动体验。

### 项目特色
- 🎄 3D 粒子圣诞树，支持动态粒子效果
- 🖐️ 手势识别控制（张开手、握拳、捏合、比耶）
- 📸 支持上传照片并集成到圣诞树上
- 💖 爱心粒子特效和烟花效果
- 🔐 密码保护页面，专属访问权限

---

## 🏗️ 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        用户界面层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  index.html  │  │index copy.html│  │   baby/      │      │
│  │  (入口页面)   │  │  (主体验页面)  │  │  (照片资源)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      核心功能层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Three.js    │  │  MediaPipe   │  │  手势识别     │      │
│  │  3D渲染引擎   │  │  Hands API   │  │  逻辑控制     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      数据与资源层                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  粒子系统     │  │  照片资源     │  │  动画状态     │      │
│  │  (4000-8000) │  │  (20张照片)   │  │  管理器      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### 页面流程图

```
用户访问 index.html
        │
        ▼
   输入暗号验证
        │
        ├─ 失败 → 提示错误
        │
        └─ 成功 → 跳转到 index copy.html
                        │
                        ▼
                  显示欢迎弹窗
                        │
                        ▼
                  开启摄像头
                        │
                        ▼
                  初始化3D场景
                        │
                        ▼
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
        手势识别循环          动画渲染循环
              │                   │
              └─────────┬─────────┘
                        │
                        ▼
                  实时交互体验
```

---

## 🛠️ 技术栈

### 前端技术
| 技术 | 版本 | 用途 |
|------|------|------|
| **Three.js** | 0.158.0 | 3D渲染引擎，创建粒子系统和3D场景 |
| **MediaPipe Hands** | Latest | 手势识别，实时追踪手部关键点 |
| **MediaPipe Camera Utils** | Latest | 摄像头视频流处理 |
| **HTML5 Canvas** | - | 纹理生成和渲染目标 |
| **WebGL** | - | GPU加速的3D图形渲染 |
| **CSS3** | - | UI样式和动画效果 |

### 外部依赖
```javascript
// CDN 引入
https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js
https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js
https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js
https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&display=swap
```

---

## 📁 目录结构

```
tree2/
├── index.html              # 入口页面 - 暗号验证
├── index copy.html         # 主体验页面 - 3D圣诞树
├── baby/                   # 照片资源目录
│   ├── 1.jpg              # 照片1
│   ├── 2.jpg              # 照片2
│   ├── ...                # ...
│   └── 20.jpg             # 照片20
└── CODE_WIKI.md           # 项目文档（本文件）
```

### 文件说明

#### index.html
- **职责**: 入口验证页面
- **功能**: 
  - 暗号输入验证
  - 验证成功后跳转到主页面
  - 显示手势操作引导

#### index copy.html
- **职责**: 主体验页面
- **功能**:
  - 3D圣诞树渲染
  - 手势识别与交互
  - 照片上传与展示
  - 粒子特效系统
  - 欢迎弹窗显示

#### baby/ 目录
- **职责**: 存储预设照片资源
- **内容**: 20张照片，自动加载到圣诞树上
- **命名规范**: 1.jpg ~ 20.jpg

---

## 🎯 主要模块职责

### 1. 场景初始化模块 (initScene)

**职责**: 初始化 Three.js 场景、相机、渲染器和灯光

**核心功能**:
```javascript
- 创建场景 (THREE.Scene)
- 设置透视相机 (THREE.PerspectiveCamera)
- 配置 WebGL 渲染器
- 添加环境光和点光源
- 初始化所有子模块
```

**关键参数**:
- 相机位置: z=15-18, y=5
- 视角: 75度
- 渲染器: 抗锯齿、高DPI支持

---

### 2. 粒子系统模块

#### 2.1 圣诞树粒子 (createTree)

**职责**: 创建圣诞树主体粒子效果

**粒子数量**: 
- index.html: 4000 个粒子
- index copy.html: 8000 个粒子

**粒子特性**:
- 螺旋上升分布
- 多彩颜色（金色、粉色、翠绿色、银白色）
- 自定义着色器实现闪烁效果
- 支持爆散、重组、旋转动画

**着色器代码**:
```glsl
// 顶点着色器
attribute float size;
attribute vec3 color;
varying vec3 vColor;
varying float vTwinkle;
uniform float time;

void main() {
    vColor = color;
    vTwinkle = sin(time * 2.5 + position.y * 1.5 + position.x * 3.0) * 0.5 + 0.5;
    vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
    gl_PointSize = size * (600.0 / -mvPosition.z);
    gl_Position = projectionMatrix * mvPosition;
}

// 片段着色器
varying vec3 vColor;
varying float vTwinkle;

void main() {
    vec4 texColor = texture2D(pointTexture, gl_PointCoord);
    if (texColor.a < 0.1) discard;
    float brightness = (0.7 + vTwinkle * 0.3);
    gl_FragColor = vec4(vColor * brightness, texColor.a * (0.6 + vTwinkle * 0.4));
}
```

#### 2.2 雪花粒子 (createSnow)

**职责**: 创建飘落的雪花效果

**粒子数量**: 1500 个

**特性**:
- 随机大小和速度
- 自然飘落动画
- 循环重生机制

#### 2.3 爱心粒子 (createFallingHearts / spawnHearts)

**职责**: 创建爱心粒子特效

**类型**:
1. **飘落爱心**: 40个持续飘落的爱心
2. **爆发爱心**: 手势触发时的爱心爆发效果

---

### 3. 手势识别模块 (detectGesture)

**职责**: 识别用户手势并触发相应动画

**支持的手势**:

| 手势 | 检测条件 | 触发效果 |
|------|---------|---------|
| 🖐️ 张开手 | 所有手指伸展 | 圣诞树爆散 |
| ✊ 握拳 | 所有手指弯曲 | 圣诞树重组 |
| 👌 捏合 | 拇指食指距离 < 0.06 | 放大照片 + 显示情话 |
| ✌️ 比耶 | 食指中指伸展，其他弯曲 | 放烟花 |

**手势识别算法**:
```javascript
function detectGesture(landmarks) {
    const getDist = (p1, p2) => Math.sqrt((p1.x - p2.x)**2 + (p1.y - p2.y)**2);
    
    // 手指伸展判定
    const isFingersExtended = [8, 12, 16, 20].map(idx => 
        landmarks[idx].y < landmarks[idx-2].y - 0.05
    );
    
    // 捏合判定
    const isPinching = getDist(landmarks[4], landmarks[8]) < 0.06;
    
    // 手势状态机
    if (isPinching) { /* 放大照片 */ }
    else if (isFingersExtended.every(v => v === true)) { /* 爆散 */ }
    else if (isFingersClosed.every(v => v === true)) { /* 重组 */ }
    else if (/* 比耶条件 */) { /* 放烟花 */ }
    else { /* 正常状态 */ }
}
```

---

### 4. 照片管理模块 (addPhotoToTree)

**职责**: 管理照片的上传、加载和展示

**功能**:
- 支持最多 20 张照片上传
- 自动加载预设照片 (baby/1.jpg ~ 20.jpg)
- 照片自适应比例，保持不变形
- 白色边框装饰效果
- 随机分布在圣诞树上

**照片加载流程**:
```
用户选择文件 / 自动加载预设
        ↓
FileReader 读取为 DataURL
        ↓
THREE.TextureLoader 加载纹理
        ↓
创建 PlaneGeometry 和 Mesh
        ↓
添加白色边框
        ↓
随机定位到圣诞树上
        ↓
添加到场景
```

---

### 5. 动画控制模块 (animate)

**职责**: 主渲染循环，控制所有动画效果

**动画状态**:
- `normal`: 正常旋转和呼吸效果
- `explode`: 爆散动画
- `reconstruct`: 重组动画
- `vsign`: 比耶烟花模式

**每帧更新**:
1. 更新雪花位置
2. 更新圣诞树粒子
3. 更新照片位置和旋转
4. 更新爱心粒子
5. 更新星星位置
6. 更新烟花粒子
7. 更新装饰元素
8. 渲染场景

---

### 6. 特效模块

#### 6.1 烟花效果 (spawnFirework)

**职责**: 创建烟花爆炸效果

**特性**:
- 随机位置和颜色
- 150-200 个粒子
- 球形爆炸
- 重力影响
- 渐隐消失

#### 6.2 星星效果 (createStar)

**职责**: 创建圣诞树顶部的星星

**组成**:
- 核心光球 (SphereGeometry)
- 外围光晕 (Sprite)
- 十字星芒 (Sprite)

#### 6.3 装饰效果 (createDecorations)

**职责**: 创建丝带和地面光圈

**元素**:
- 金色丝带螺旋缠绕
- 白色丝带辅助装饰
- 多层地面光圈

---

## 🔑 关键类与函数说明

### 全局变量

```javascript
let scene, camera, renderer;           // Three.js 核心对象
let treeParticles;                     // 圣诞树粒子系统
let snowParticles;                     // 雪花粒子系统
let star;                              // 顶部星星
let fireworks = [];                    // 烟花数组
let ribbon;                            // 丝带装饰
let groundCircles = [];                // 地面光圈
let treePositions = [];                // 树粒子当前位置
let treeTargetPositions = [];          // 树粒子目标位置
let gestureState = 'normal';           // 手势状态
let photoMeshes = [];                  // 照片网格数组
let photoTargets = [];                 // 照片目标位置
let heartParticles = [];               // 爱心粒子数组
let fallingHearts = [];                // 飘落爱心数组
let activePhoto = null;                // 当前激活的照片
let pinchCooldown = 0;                 // 捏合冷却时间
```

### 核心函数

#### initScene()
- **位置**: index.html:208, index copy.html:312
- **功能**: 初始化整个3D场景
- **调用时机**: 页面加载完成后
- **返回值**: 无

#### createTree()
- **位置**: index.html:307, index copy.html:421
- **功能**: 创建圣诞树粒子系统
- **参数**: 无
- **返回值**: 无
- **关键逻辑**: 
  - 计算粒子螺旋分布
  - 设置粒子颜色和大小
  - 创建自定义着色器材质

#### createSnow()
- **位置**: index.html:274, index copy.html:398
- **功能**: 创建雪花粒子系统
- **参数**: 无
- **返回值**: 无

#### createStar()
- **位置**: index.html:432, index copy.html:600
- **功能**: 创建顶部星星
- **参数**: 无
- **返回值**: 无

#### createDecorations()
- **位置**: index.html:388, index copy.html:559
- **功能**: 创建装饰元素
- **参数**: 无
- **返回值**: 无

#### createCircleTexture()
- **位置**: index.html:469, index copy.html:641
- **功能**: 创建圆形渐变纹理
- **参数**: 无
- **返回值**: THREE.CanvasTexture
- **用途**: 用于粒子渲染，创建柔和的圆形效果

#### spawnFirework()
- **位置**: index.html:487, index copy.html:654
- **功能**: 生成烟花效果
- **参数**: 无
- **返回值**: 无

#### addPhotoToTree(src, index)
- **位置**: index.html:529, index copy.html:694
- **功能**: 添加照片到圣诞树
- **参数**: 
  - src: 图片路径或 DataURL
  - index: 照片索引 (0-19)
- **返回值**: 无

#### animate()
- **位置**: index.html:573, index copy.html:724
- **功能**: 主渲染循环
- **参数**: 无
- **返回值**: 无
- **帧率**: 60 FPS (requestAnimationFrame)

#### detectGesture(landmarks)
- **位置**: index.html:774, index copy.html:887
- **功能**: 检测手势并更新状态
- **参数**: landmarks - MediaPipe 手部关键点数组
- **返回值**: 无

#### spawnHearts(pos)
- **位置**: index.html:821, index copy.html:951
- **功能**: 在指定位置生成爱心粒子
- **参数**: pos - THREE.Vector3 位置
- **返回值**: 无

#### getLoveMessage(src) [仅 index copy.html]
- **位置**: index copy.html:831
- **功能**: 根据照片路径返回对应的情话
- **参数**: src - 照片路径
- **返回值**: String - 情话文本

#### createSpecialHearts() [仅 index copy.html]
- **位置**: index copy.html:856
- **功能**: 创建特殊的爱心飞出动画
- **参数**: 无
- **返回值**: 无

#### onWindowResize()
- **位置**: index.html:739, index copy.html:824
- **功能**: 窗口大小改变时调整渲染器
- **参数**: 无
- **返回值**: 无

---

## 🔗 依赖关系

### 模块依赖图

```
┌─────────────────────────────────────────────────────┐
│                   index copy.html                    │
│  ┌──────────────────────────────────────────────┐  │
│  │              initScene()                      │  │
│  │  ┌────────┬────────┬────────┬────────┐      │  │
│  │  │createSnow│createTree│createStar│createDec│      │  │
│  │  └────────┴────────┴────────┴────────┘      │  │
│  └──────────────────────────────────────────────┘  │
│                        ↓                            │
│  ┌──────────────────────────────────────────────┐  │
│  │              animate()                        │  │
│  │  ┌────────┬────────┬────────┬────────┐      │  │
│  │  │雪花动画│树粒子动画│照片动画│特效动画│      │  │
│  │  └────────┴────────┴────────┴────────┘      │  │
│  └──────────────────────────────────────────────┘  │
│                        ↓                            │
│  ┌──────────────────────────────────────────────┐  │
│  │         MediaPipe Hands Callback              │  │
│  │  ┌────────────────────────────────────┐      │  │
│  │  │      detectGesture(landmarks)       │      │  │
│  │  └────────────────────────────────────┘      │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 外部库依赖

```
Three.js (3D渲染)
    ├── Scene (场景管理)
    ├── PerspectiveCamera (相机)
    ├── WebGLRenderer (渲染器)
    ├── BufferGeometry (几何体)
    ├── ShaderMaterial (着色器材质)
    ├── Points (粒子系统)
    ├── Mesh (网格对象)
    ├── TextureLoader (纹理加载)
    └── Light (灯光系统)

MediaPipe Hands (手势识别)
    ├── Hands (手部检测)
    ├── Camera (摄像头工具)
    └── Landmarks (关键点数据)
```

### 数据流

```
摄像头视频流
    ↓
MediaPipe Hands 处理
    ↓
手部关键点数据 (21个关键点)
    ↓
detectGesture() 分析
    ↓
更新 gestureState
    ↓
animate() 响应状态变化
    ↓
更新粒子/照片位置
    ↓
渲染到 Canvas
```

---

## 🚀 项目运行方式

### 环境要求

- **浏览器**: Chrome 90+ / Edge 90+ / Firefox 88+ / Safari 14+
- **摄像头**: 需要摄像头权限
- **网络**: 需要访问 CDN 资源
- **协议**: 必须通过 HTTP/HTTPS 协议访问（本地开发需使用本地服务器）

### 本地运行

#### 方法 1: 使用 Python 简易服务器

```bash
# 进入项目目录
cd tree2

# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

访问: `http://localhost:8000`

#### 方法 2: 使用 Node.js 服务器

```bash
# 安装 http-server
npm install -g http-server

# 进入项目目录
cd tree2

# 启动服务器
http-server -p 8000
```

访问: `http://localhost:8000`

#### 方法 3: 使用 VS Code Live Server

1. 安装 Live Server 扩展
2. 右键点击 `index.html`
3. 选择 "Open with Live Server"

### 使用流程

1. **访问入口页面**
   ```
   http://localhost:8000/index.html
   ```

2. **输入暗号验证**
   - 点击 "请输入我们的专属暗号~" 按钮
   - 输入暗号: `爱嘉欣`
   - 验证成功后自动跳转

3. **主页面交互**
   - 允许摄像头权限
   - 查看欢迎弹窗和操作指南
   - 开始手势交互

4. **手势操作**
   - 🖐️ 张开手: 圣诞树爆散
   - ✊ 握拳: 圣诞树重组
   - 👌 捏合: 放大照片 + 显示情话
   - ✌️ 比耶: 放烟花

5. **上传照片** (可选)
   - 点击 "添加照片点这里！" 按钮
   - 选择最多 20 张照片
   - 照片会自动替换预设照片

### 部署到生产环境

#### 静态托管部署

项目可以部署到任何静态文件托管服务:

- **GitHub Pages**
- **Netlify**
- **Vercel**
- **阿里云 OSS**
- **腾讯云 COS**

#### 部署步骤 (以 GitHub Pages 为例)

```bash
# 1. 初始化 Git 仓库
git init

# 2. 添加所有文件
git add .

# 3. 提交
git commit -m "Initial commit"

# 4. 关联远程仓库
git remote add origin https://github.com/username/repo-name.git

# 5. 推送
git push -u origin main

# 6. 在 GitHub 仓库设置中启用 GitHub Pages
#    Settings -> Pages -> Source: main branch
```

### 注意事项

1. **HTTPS 要求**: MediaPipe Hands 在某些浏览器中需要 HTTPS 环境
2. **摄像头权限**: 首次访问需要用户授权摄像头权限
3. **浏览器兼容性**: 推荐使用最新版 Chrome 浏览器
4. **性能优化**: 
   - 粒子数量可根据设备性能调整
   - `modelComplexity` 可设置为 0 以提升性能
5. **隐私保护**: 
   - 暗号验证使用 localStorage 存储
   - 照片仅在本地处理，不上传服务器

---

## 📊 性能参数

### 粒子系统配置

| 参数 | index.html | index copy.html | 说明 |
|------|-----------|----------------|------|
| PARTICLE_COUNT | 4000 | 8000 | 圣诞树粒子数量 |
| SNOW_COUNT | 1500 | 1500 | 雪花粒子数量 |
| HEART_COUNT | - | 40 | 飘落爱心数量 |
| MAX_PHOTOS | 20 | 20 | 最大照片数量 |

### MediaPipe Hands 配置

```javascript
{
    maxNumHands: 1,              // 最多检测 1 只手
    modelComplexity: 0,          // 模型复杂度 (0=轻量, 1=标准)
    minDetectionConfidence: 0.5, // 最小检测置信度
    minTrackingConfidence: 0.5   // 最小追踪置信度
}
```

### 渲染性能

- **目标帧率**: 60 FPS
- **渲染器**: WebGL 2.0 (优先) / WebGL 1.0 (降级)
- **抗锯齿**: 启用
- **像素比**: 使用设备原生像素比

---

## 🎨 视觉设计

### 配色方案

#### index.html (银白色主题)
- 背景: `#000000` (纯黑)
- 主色: `#ffffff` (纯白)
- 辅助色: `rgba(255, 255, 255, 0.2)` (半透明白)

#### index copy.html (浪漫粉色主题)
- 背景: `#000000` (纯黑)
- 主色: `#ffb6c1` (浅粉色)
- 辅助色: `#e6e6fa` (薰衣草色)
- 强调色: `#ff1493` (深粉色)

### 字体

- **主字体**: Cinzel (Google Fonts)
- **字重**: 400 (Regular), 700 (Bold)
- **特征**: 衬线字体，优雅古典风格

### 动画效果

1. **粒子闪烁**: 基于时间和位置的 sin 函数
2. **雪花飘落**: 重力 + 横向摆动
3. **树体旋转**: 恒定角速度旋转
4. **照片呼吸**: 轻微缩放和位置波动
5. **爱心飘落**: 重力 + 旋转
6. **烟花爆炸**: 球形扩散 + 重力 + 渐隐

---

## 🔧 自定义与扩展

### 修改粒子数量

编辑 `PARTICLE_COUNT` 常量:
```javascript
const PARTICLE_COUNT = 8000; // 调整此值
```

### 修改手势灵敏度

调整 `detectGesture()` 中的阈值:
```javascript
const isPinching = getDist(landmarks[4], landmarks[8]) < 0.06; // 调整 0.06
const isFingersExtended = [8, 12, 16, 20].map(idx => 
    landmarks[idx].y < landmarks[idx-2].y - 0.05 // 调整 0.05
);
```

### 添加新的情话

编辑 `getLoveMessage()` 函数:
```javascript
function getLoveMessage(src) {
    if (!src) return '';
    if (src.includes('baby/21.jpg')) return '新的情话内容~';
    // ... 添加更多
    return '';
}
```

### 修改暗号

编辑 `index.html` 中的验证逻辑:
```javascript
if (code === '爱嘉欣') { // 修改此处
    localStorage.setItem('authenticated', 'true');
    window.location.href = 'index copy.html';
}
```

### 添加新的手势

1. 在 `detectGesture()` 中添加检测逻辑
2. 定义新的 `gestureState` 状态
3. 在 `animate()` 中添加对应的动画逻辑

---

## 📝 开发笔记

### 关键技术点

1. **粒子系统优化**
   - 使用 BufferGeometry 提升性能
   - 自定义着色器实现复杂效果
   - 避免每帧创建新对象

2. **手势识别稳定性**
   - 使用冷却时间防止误触发
   - 多帧确认机制
   - 阈值调优

3. **照片加载优化**
   - 异步加载纹理
   - 自动释放旧纹理
   - 保持宽高比

4. **动画平滑性**
   - 使用 lerp 插值
   - requestAnimationFrame 同步
   - 状态机管理

### 已知问题

1. **iOS Safari 兼容性**: 部分动画效果可能不流畅
2. **移动设备性能**: 粒子数量过多可能导致卡顿
3. **摄像头权限**: 用户拒绝后无法重新请求

### 未来优化方向

1. 添加 WebXR 支持，实现 VR/AR 体验
2. 使用 Web Workers 处理手势识别
3. 实现照片云存储
4. 添加更多手势和特效
5. 支持多人互动

---

## 📄 许可证

本项目为私人项目，仅供个人使用。

---

## 👥 贡献者

- **开发者**: 项目创建者
- **设计**: 项目创建者
- **灵感来源**: 爱情与创意

---

*最后更新: 2026-05-08*
