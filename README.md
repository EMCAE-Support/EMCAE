# EMCAE — 大型电磁工业软件产品库

**电子科技大学 · 大型电磁工业软件教育部重点实验室**  
*Key Laboratory of Large-Scale Electromagnetic Industrial Software, Ministry of Education, University of Electronic Science and Technology of China (UESTC)*

[**简体中文**](#cn) | [**English**](#english)

---

<a id="cn"></a>

## 一、关于重点实验室与 EMCAE

**大型电磁工业软件教育部重点实验室**依托**电子科技大学**建设，面向电子信息、航空航天与高端装备等领域的工程仿真需求，聚焦计算电磁学、底层核心数值算法、几何建模处理与自适应计算网格等关键共性技术，致力于推进自主可控电磁工业软件的研发与应用。

**`EMCAE`**（Electromagnetic Computer-Aided Engineering）是实验室设立的**官方软件产品发布与技术支持仓库**，用于统一承载并发布实验室对外公开的软件产品、开发包（SDK）及配套技术文档。

---

## 二、当前发布产品

当前本库公开发布的产品如下（后续如有版本更新或相关公开成果将在此同步维护）：

| 产品名称 | 当前版本 | 目录 / 独立发布仓 | 交付形态 | 支持平台 | 简介 |
| --- | --- | --- | --- | --- | --- |
| **天枢网格**<br>*(TianShuMesh)* | `2026 R1`<br>*(2026-12-16)* | [`TianShuMesh_2026_R1/`](TianShuMesh_2026_R1/)<br>[独立发布仓 ↗](https://github.com/TianShuMesh/TianShuMesh_2026_R1) | **独立桌面软件**（Win10/11 版 & Win7 SP1 专用版双安装包）<br>**C++ SDK**（Release / Debug + Win7 运行库）<br>中英文手册与工程算例 | **桌面软件**：Windows 11 x64（兼容 Windows 10 1607+ x64，默认包）；Windows 7 SP1 x64（专用包）<br>**C++ SDK**：Windows 7 SP1 x64 ~ Windows 11 x64（Win7 运行需复制 `Win7_Offline_Runtime_x64/` 内 52 个 DLL） | 面向电磁多物理场有限元仿真的自适应非结构网格生成软件与 C++ 开发包 |

### 天枢网格（TianShuMesh 2026 R1）简介

[**天枢网格（TianShuMesh）**](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/README.md) 底层共用一套高性能几何与非结构网格计算内核，覆盖 CAD 几何检查与自动清理、非流形虚拟几何层构建、先验自适应尺寸场控制、1D/2D/3D 递进式网格剖分、显式周期面匹配、生成后自适应细化、多准则质量优化与属性映射，对外同步提供两种交付形态：

- **天枢网格独立桌面软件**：基于原生 **C++ / MFC + HOOPS + ACIS + VTK 9.5**（不依赖 `.NET`），按目标系统分别提供 **Windows 11 x64（兼容 Windows 10 1607+ x64）默认安装包**（`v1.0.0.2`）与 **Windows 7 SP1 x64 专用安装包**（`v1.0.0.4`，同步 2026-12-16 `v1.0.0.2` 功能更新，内置 App-Local UCRT、VC++、MFC 与 Mesa OpenGL 运行库，支持免提权安装运行）；集工程管理（`.mproj`）、参数化特征建模与多格式 CAD 导入、几何诊断与可选自动化模型修复（支持直接在原始模型上设置条件、局部/自定义加密及划分网格）、电磁材料/边界/激励前处理、2D/3D 自适应剖分与周期主从面配对、网格质量优化、三维交互切平面及 20+ 指标质量评价图表于一体，并内置 9 套工程练习案例库。
- **天枢网格 C++ SDK**：面向有限元求解器研发与二次开发团队，提供 10 个模块化 C++ 动态库（`EModel`、`EMesh`、`EModelRepair`、`EMeshAttribute`、`EEdgeMeshGenerate`、`ESurfMeshGenerate`、`ESurfMeshGeneratDA`、`EVolumMeshGenerate`、`EMeshAdaptiveRefine`、`EMeshOptimization` 及 `CommonSupport` 支持库）、22 个公开头文件、Release/Debug 双配置导入库与运行库、4 套开箱即编译的 Visual Studio 2022 示例工程、5 组典型电磁结构 SAT 算例，以及 **Windows 7 SP1 x64 运行库目录**（`Win7_Offline_Runtime_x64/`，52 个官方 App-Local DLL，在 Win7 上运行 Release 程序时一并复制到 EXE 同目录即可）。

**快速文档入口：**
- [天枢网格 2026 R1 详细说明](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/README.md)
- [中文软件发布说明 (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/天枢网格_2026_R1_Release_Note.pdf) · [English Release Notes (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/TianShuMesh_2026_R1_Release_Note.pdf)
- [独立桌面软件帮助文档 (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/天枢网格_2026_R1_独立桌面软件_帮助文档.pdf) · [Desktop Software Help (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/TianShuMesh_2026_R1_Standalone%20Desktop%20Software_Help.pdf)
- [C++ SDK 帮助文档 (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/天枢网格_2026_R1_SDK_帮助文档.pdf) · [C++ SDK Manual (PDF)](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/TianShuMesh_2026_R1_SDK_Help.pdf) · [SDK 快速接入指南](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/TianShuMesh_2026_R1_SDK/README.md) · [Win7 运行库说明](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/TianShuMesh_2026_R1_SDK/Win7_Offline_Runtime_x64/README.md)

---

## 三、仓库结构与获取方式

### 1. 目录结构

```text
EMCAE/
├── README.md                        # 仓库说明文档（本文件）
├── .gitmodules                      # Git 子模块映射配置
└── TianShuMesh_2026_R1/             # [子模块] 天枢网格 2026 R1 发布仓
    ├── README.md                    # 天枢网格产品说明、快速上手与目录索引
    ├── TianShuMesh_2026_R1_Standalone_Win10-11_x64_Setup.exe   # 独立桌面软件 Windows 11 / 10 x64 默认安装包（v1.0.0.2）
    ├── TianShuMesh_2026_R1_Standalone_Win7-SP1_x64_Setup.exe   # 独立桌面软件 Windows 7 SP1 x64 专用安装包（v1.0.0.4）
    ├── TianShuMesh_2026_R1_SDK/                                # 自包含 C++ SDK（头文件 / 库 / Win7 运行库 / 示例 / 算例）
    └── *.pdf / *.pptx               # 中英文发布说明、桌面软件手册、SDK 手册与技术介绍
```

### 2. 克隆与拉取指南

子模块中的大体积安装程序与技术文稿通过 [Git LFS](https://git-lfs.com) 托管，克隆前请确认本机已执行 `git lfs install`（也可直接访问 [天枢网格独立发布仓](https://github.com/TianShuMesh/TianShuMesh_2026_R1) 获取）：

```bash
git lfs install

# 克隆主仓并一并拉取子模块
git clone --recurse-submodules https://github.com/EMCAE-Support/EMCAE.git
```

若已克隆主仓，可按需初始化或同步更新子模块：

```bash
git pull
git submodule sync --recursive
git submodule update --init --recursive
```

---

## 四、知识产权与许可说明

1. 本库发布的软件、SDK、文档及配套算例，除另有明确书面声明外，均为非开源的二进制评估或授权发行产品，其全部著作权及相关知识产权归**电子科技大学大型电磁工业软件教育部重点实验室**及对应研发团队所有。
2. 免费评估试用范围、试用期限（如随包嵌入式第三方几何/渲染运行库的 90 天评估期限制）、商业使用限制、禁止逆向工程及禁止二次分发等具体条款，均以产品目录下的《软件发布说明（Release Notes）》及最终用户许可协议（EULA）为准。
3. 如需长期科研教学授权、商业集成许可或技术合作，请通过下方官方渠道联系。

---

## 五、技术支持与联系方式

- **研发单位**：电子科技大学 · 大型电磁工业软件教育部重点实验室
- **仓库地址**：https://github.com/EMCAE-Support/EMCAE
- **联系邮箱**：`emcae.support@gmail.com`
- **天枢网格问题反馈（Issues）**：https://github.com/TianShuMesh/TianShuMesh_2026_R1/issues
- **天枢网格技术支持邮箱**：`tianshumesh@gmail.com`

---

<a id="english"></a>

# EMCAE — Electromagnetic Industrial Software Repository

**Key Laboratory of Large-Scale Electromagnetic Industrial Software, Ministry of Education**  
*University of Electronic Science and Technology of China (UESTC)*

## 1. About the Key Laboratory & EMCAE

The **Key Laboratory of Large-Scale Electromagnetic Industrial Software (Ministry of Education)** at the **University of Electronic Science and Technology of China (UESTC)** focuses on core numerical algorithms, geometric modeling, and adaptive mesh generation for electromagnetic and multiphysics engineering simulation.

**`EMCAE`** (*Electromagnetic Computer-Aided Engineering*) is the Laboratory's **official software release and technical support repository**, hosting publicly released software packages, SDKs, and documentation.

## 2. Current Release

| Product | Version | Submodule / Standalone Portal | Deliverables | Supported OS | Summary |
| --- | --- | --- | --- | --- | --- |
| **TianShuMesh**<br>*(天枢网格)* | `2026 R1`<br>*(2026-12-16)* | [`TianShuMesh_2026_R1/`](TianShuMesh_2026_R1/)<br>[GitHub Repo ↗](https://github.com/TianShuMesh/TianShuMesh_2026_R1) | **Standalone Desktop Software** (Win10/11 & Win7 SP1 installers)<br>**C++ SDK** (Release / Debug + Win7 runtime pack)<br>Bilingual Manuals & Cases | **Desktop**: Windows 11 x64 (compatible with Windows 10 1607+ x64, default installer); Windows 7 SP1 x64 (dedicated installer)<br>**C++ SDK**: Windows 7 SP1 – Windows 11 x64 (copy the 52 DLLs in `Win7_Offline_Runtime_x64/` for Win7) | Adaptive unstructured mesh generation software & C++ SDK for electromagnetic and multiphysics FEM simulation |

### TianShuMesh 2026 R1 Overview

[**TianShuMesh 2026 R1**](https://github.com/TianShuMesh/TianShuMesh_2026_R1/blob/main/README.md) provides an end-to-end pre-processing pipeline covering automated dirty-CAD cleanup, non-manifold virtual geometry construction, SPD metric-tensor adaptive sizing fields, dual-engine 2D surface meshing (Constrained Delaunay & AFT), 3D boundary-conforming tetrahedral meshing, explicit high-precision periodic face pairing, solver-driven a posteriori refinement, and multi-criteria mesh quality optimization:

- **TianShuMesh Standalone Desktop Software**: Native **C++ / MFC + HOOPS + ACIS + VTK 9.5** application (no `.NET` required) shipping dedicated installers for **Windows 11 x64 (compatible with Windows 10 1607+ x64, default)** (`v1.0.0.2`) and **Windows 7 SP1 x64** (`v1.0.0.4`, carrying the 2026-12-16 `v1.0.0.2` workflow update and bundling App-Local UCRT, VC++, MFC, and Mesa OpenGL runtimes for elevation-free installation), integrating `.mproj` project management, parametric feature modeling, CAD import and optional Model Repair (supporting direct condition setup, local/custom refinement, and meshing on raw CAD), material/boundary/excitation assignment, 2D/3D meshing & optimization, X/Y/Z clipping planes, and 20+ quality evaluation metrics/charts.
- **TianShuMesh C++ SDK**: Self-contained Windows x64 (`MSVC v143` / `C++20`) development kit exposing 10 modular libraries, 22 public headers, Release/Debug binaries, 4 ready-to-run Visual Studio 2022 example projects, 5 electromagnetic CAD benchmark cases, and a **`Win7_Offline_Runtime_x64/`** runtime folder (52 official Microsoft App-Local DLLs to copy next to your Release `.exe` on Windows 7 SP1 x64).

## 3. Getting the Repository

Large installer and presentation files inside the submodule are hosted via [Git LFS](https://git-lfs.com). Ensure `git lfs install` has been configured before cloning:

```bash
git lfs install
git clone --recurse-submodules https://github.com/EMCAE-Support/EMCAE.git
```

For an existing checkout, run these commands from the EMCAE repository root to update the submodule URL and check out the release pinned by EMCAE.

```bash
git pull
git submodule sync --recursive
git submodule update --init --recursive
```

## 4. Licensing & Contact

Software packages, SDKs, and documentation distributed in this repository are proprietary works owned by the **Key Laboratory of Large-Scale Electromagnetic Industrial Software (Ministry of Education) at UESTC** and the respective development teams, provided under their End-User License Agreements (EULA) for internal evaluation unless otherwise licensed in writing. Please refer to the product's Release Notes for complete licensing terms.

- **Organization**: University of Electronic Science and Technology of China (UESTC) · Key Laboratory of Large-Scale Electromagnetic Industrial Software (MOE)
- **EMCAE Contact**: `emcae.support@gmail.com`
- **Issue Tracker (TianShuMesh)**: https://github.com/TianShuMesh/TianShuMesh_2026_R1/issues
- **TianShuMesh Support & Licensing**: `tianshumesh@gmail.com`

---

© 2026 电子科技大学 · 大型电磁工业软件教育部重点实验室 | University of Electronic Science and Technology of China (UESTC) · Key Lab of Large-Scale Electromagnetic Industrial Software, MOE
