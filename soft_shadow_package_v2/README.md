# 实时软阴影技术完全指南

> 从 Shadow Mapping、PCF、PCSS、VSM/MSM 到 Distance Field Soft Shadows 的系统化学习笔记
>
> 面向有编程基础、但图形学和概率论刚入门的读者 —— 每个公式都有推导，每个符号都有解释

---

## 📖 项目简介

这是一份关于**实时渲染中软阴影技术**的完整学习笔记。从最基础的"什么是软阴影"开始，循序渐进地覆盖了 Shadow Map 系和 Distance Field 系两条技术路线，包含通俗直觉解释、严格数学推导和 12 张技术示意图。

### 写作原则

1. **每个数学符号第一次出现时，都会用一句话解释它是什么**
2. **每个公式不会直接扔出来**，而是先讲"遇到了什么问题"→"为什么这个公式能解决"→"给出公式"→"逐步推导"
3. **复杂推导拆成一步一步**，每一步都有文字说明
4. **抽象概念用编程类比或日常类比**帮助理解

---

## 📂 目录结构

```
soft-shadow-guide/
├── README.md                          ← 你正在看的文件
├── 实时软阴影技术完全指南.md            ← 主文档（完整讲解）
└── figs/                              ← 技术示意图（12张）
    ├── 01_hard_vs_soft.png           ← 硬阴影 vs 软阴影
    ├── 02_shadow_map.png             ← Shadow Map 工作流程
    ├── 03_pcf.png                    ← PCF 3×3 采样核
    ├── 04_pcss_penumbra.png          ← PCSS 半影宽度相似三角形推导
    ├── 05_vsm_cantelli.png           ← VSM 深度分布与 Cantelli 不等式
    ├── 06_msm_cdf.png                ← MSM 不同阶矩的 CDF 拟合
    ├── 07_mipmap.png                 ← Mipmap 层级范围查询
    ├── 08_sat.png                    ← SAT 二维前缀和查询
    ├── 09_sphere_tracing.png         ← Sphere Tracing 自适应步进
    ├── 10_dfss_angle.png             ← DFSS 的 d/t 角度启发式
    ├── 11_light_bleeding.png         ← VSM 光泄漏 artifact
    └── 12_tech_tree.png              ← 完整技术树总览
```

---

## 🗺️ 内容概览

### 第零章：软阴影到底是什么？
- 从日常例子引入：点光源 vs 面积光源
- 从"数光线"的离散求和过渡到连续积分
- 软阴影的数学本质：$V(P) = \frac{1}{A_L} \int_{A_L} V(P,L)\,dA$
- Umbra（本影）与 Penumbra（半影）

### 第一章：渲染方程——阴影在光照中的位置
- 渲染方程完整形式与逐符号解释
- 可见性函数 $V$ 在光照计算中的作用

### 第二章：Shadow Mapping——一切的起点
- 核心思想：把光线求交转换成深度比较
- 深度、光源空间等基础概念
- Shadow Map 的数学定义与遮挡判断
- Shadow Aliasing（阴影锯齿）的来源

### 第三章：PCF——第一次尝试软化边缘
- 核心思想：多次比较取平均
- 关键细节：为什么滤波的是"比较结果"而不是"深度"
- 从 Monte Carlo 角度理解 PCF
- PCF 的根本局限：不是真正的软阴影

### 第四章：PCSS——让阴影软度随几何变化
- 三步走：Blocker Search → Penumbra Estimation → PCF
- **半影宽度的完整相似三角形推导**：$w_P = w_L \cdot \frac{d_R - d_B}{d_B}$
- 公式的物理直觉（光源大小、距离关系）
- PCSS 的性能代价

### 第五章：VSM——从样本空间跳到统计空间
- 预备知识：随机变量、期望、方差（带编程类比）
- 为什么要存 $depth^2$ 而不是直接存方差
- **Cantelli 不等式的完整六步推导**：从 Markov 不等式到最优参数选择
- VSM 的直觉与巨大优势
- 致命缺陷：Light Bleeding（光泄漏）的数学根源

### 第六章：MSM——用更多矩修复光泄漏
- 什么是"矩"：1~4阶矩的物理含义
- 为什么 4 阶矩能解决两层遮挡
- CDF 重建的工作流程
- MSM 的代价与上限

### 第七章：Range Query——怎么快速拿到区域均值
- Mipmap：硬件友好的分层平均（LOD 概念）
- SAT：精确的二维前缀和（容斥原理）
- 本质对比：数学最优 ≠ 硬件最优
- 与 VSM/MSM 的结合方式

### 第八章：Distance Field Soft Shadows——另一条完全不同的路
- 什么是 Distance Field / SDF
- Sphere Tracing：自适应光线步进
- **Lipschitz 性质**：Sphere Tracing 的数学基础
- Distance Field 软阴影核心公式：$S = \min_t (k \cdot d/t)$
- 为什么 $d/t$ 合理（角度启发式）
- 与 Cone Tracing 的联系
- 工程现实：Voxelized Distance Field
- 优缺点总结

### 第九章：统一框架——所有技术的共同本质
- 两条技术路线：Shadow Map 系 vs Distance Field 系
- 统一抽象：Geometry → Representation → Visibility Approximation
- 数据表示换计算量的核心思想
- 技术演进路线图

### 第十章：最重要的公式速查表

### 第十一章：最终理解
- 软阴影不是模糊
- 实时图形学的核心：16.67ms 帧预算下的权衡
- 这个专题训练的能力

---

## 🌳 技术路线图

```
                    阴影问题
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
      Shadow Map              Distance Field
      (2D 深度表示)            (3D 距离表示)
          │                         │
     ┌────┴────┐              Sphere Tracing
     │         │                    │
    PCF       VSM                   ▼
     │         │           Distance Soft Shadow
    PCSS      MSM
```

### Shadow Map 系演进

```
Hard Shadow（硬阴影）
    ↓ 解决 Aliasing（锯齿）
PCF（固定核滤波）
    ↓ 解决 Fixed Kernel（核不随距离变）
PCSS（自适应半影估计）
    ↓ 解决 Too Many Samples（采样太多）
VSM（O(1) 统计估计）
    ↓ 解决 Light Bleeding（光泄漏）
MSM（高阶矩 CDF 重建）
```

### Distance Field 系

```
Distance Field（距离场）
    + Sphere Tracing（自适应球体追踪）
    + d/t 几何启发式
    → 直接从几何表示估计可见性
```

---

## 📐 核心公式

| 技术 | 公式 |
|------|------|
| 软阴影本质 | $V(P) = \frac{1}{A_L} \int_{A_L} V(P,L)\,dA$ |
| Shadow Map | $V = \mathbf{1}[z_r \le D(u,v)]$ |
| PCF | $V = \frac{1}{N}\sum_{i=1}^N \mathbf{1}[z_r \le z_i]$ |
| PCSS 半影 | $w_P = w_L \cdot \frac{d_R - d_B}{d_B}$ |
| VSM 方差 | $\sigma^2 = E[X^2] - E[X]^2$ |
| Cantelli | $P(X \ge t) \le \frac{\sigma^2}{\sigma^2 + (t-\mu)^2}$ |
| MSM 矩 | $m_k = E[X^k],\ k=1,2,3,4$ |
| SAT 查询 | $R = S_{BR} - S_{BL} - S_{TR} + S_{TL}$ |
| Sphere Tracing | $\mathbf{p}_{n+1} = \mathbf{p}_n + d(\mathbf{p}_n)\cdot\mathbf{r}$ |
| DFSS | $S = \min_t \left(k \cdot \frac{d(\mathbf{p}(t))}{t}\right)$ |

---

## 🚀 使用说明

### 在线阅读
直接用任何 Markdown 编辑器打开 `实时软阴影技术完全指南.md` 即可。文档中的图片使用相对路径 `figs/xxx.png`，确保 `figs/` 文件夹和文档在同一目录下。

### 推荐编辑器
- **VS Code** + Markdown Preview Enhanced 插件（支持 LaTeX 公式渲染）
- **Typora**（所见即所得，公式渲染美观）
- **Obsidian**（适合知识管理和双链笔记）

### 学习顺序建议
1. **先吃透 Shadow Map → PCF → PCSS**（这条线最直观，几何感强）
2. **再啃 VSM → MSM**（需要概率论基础，文档第五章有预备知识复习）
3. **最后看 Distance Field**（完全不同的思路，单独理解）
4. **第九章统一框架**放在最后看，用来串联所有知识点

---

## 📚 参考资料

- **GAMES101** - 闫令琪，现代计算机图形学入门（Shadow Mapping 基础）
- **GAMES202** - 闫令琪，高质量实时渲染（PCF/PCSS/VSM/MSM/Distance Field）
- **Donnelly & Lauritzen, "Variance Shadow Maps"** (2006) - VSM 原始论文
- **Peters & Klein, "Efficient Moment Shadow Mapping"** (2015) - MSM 相关工作
- **Sousa et al., "Crysis Next Gen Effects"** (2008) - PCSS 工程实现
- **Hart, "Sphere Tracing: A Robust Method for the Antialiased Ray Tracing of Implicit Surfaces"** (1996) - Sphere Tracing 原始论文
- **PBRT** - Physically Based Rendering: From Theory to Implementation（光线追踪与渲染方程）

---

## 📝 笔记说明

本笔记基于个人学习过程整理，旨在将散落在各课程、论文、博客中的软阴影知识串联成一个完整体系。写作中尽量做到：

- **从零开始**：假设读者只有基础编程和高中数学知识
- **循序渐进**：每个概念建立在前一个概念之上
- **推导完整**：关键公式给出完整推导过程，不跳步
- **直觉优先**：先讲"为什么"，再讲"是什么"，最后讲"怎么做"

如有错误或不清晰之处，欢迎指正。

---

## 📄 License

本笔记仅供学习交流使用。
