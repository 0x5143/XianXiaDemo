# 仙侠游戏项目模板 (Xianxia Game Template)

一个完整的 Unity 仙侠游戏开发框架，包含角色系统、布料模拟、特效系统、和仙气质感的实现。

## 📋 项目概述

这是一个专为开发仙侠题材游戏设计的 Unity 项目模板，包含：

- 🎭 角色系统（衣物、飘带、发型等布料模拟）
- ✨ 仙侠特效系统（仙气、发光、粒子效果）
- 🎨 Shader 库（仙侠风格的着色器）
- 🏗️ 架构框架（易于扩展）
- 📦 完整的演示场景

## 🎯 功能特性

### 已实现
- ✅ 布料物理模拟系统
- ✅ 仙侠风格 Shader
- ✅ 粒子特效系统
- ✅ 角色管理器
- ✅ 动画系统集成
- ✅ 配置系统

### 计划中
- 🔜 多人网络同步
- 🔜 PvP/PvE 系统
- 🔜 技能系统
- 🔜 副本系统

## 📁 项目结构

```plaintext
XianxiaGameTemplate/
├── Assets/
│   ├── Scripts/
│   │   ├── Character/           # 角色系统
│   │   ├── Cloth/              # 布料模拟
│   │   ├── Effects/            # 特效系统
│   │   ├── Shaders/            # 着色器
│   │   ├── UI/                 # UI 系统
│   │   ├── Utils/              # 工具类
│   │   └── Core/               # 核心系统
│   ├── Shaders/                # 着色器文件
│   ├── Materials/              # 材质文件
│   ├── Prefabs/                # 预制体
│   ├── Scenes/                 # 场景
│   ├── Animations/             # 动画文件
│   ├── Textures/               # 纹理资源
│   ├── ParticleSystems/        # 粒子系统预设
│   └── Resources/              # 资源配置
├── Docs/                       # 文档
├── README.md
└── .gitignore
