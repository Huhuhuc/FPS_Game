# FPS_Game

基于 Unreal Engine 5.7 制作的第一人称射击 Demo，主要用于展示 UE 蓝图客户端开发与 FPS 基础玩法实现。

## 项目内容

- 第一人称角色移动、视角控制与 Enhanced Input 输入配置
- VIRTUS 武器与开火动画
- MetaSound 武器音效
- 子弹命中效果、表面类型与物理材质配置

主要蓝图位于 `Content/Code/`，武器资源位于 `Content/XL_FPSPack/`，关卡文件为 `Content/Untitled.umap`。

## 打开与体验

1. 安装 Unreal Engine 5.7。
2. 克隆本仓库并打开 `FPS_Game.uproject`。
3. 在内容浏览器中打开 `Content/Untitled.umap`，点击工具栏的 **Play** 进入体验。

项目输入配置使用 Enhanced Input；可在 `Content/Code/Player/System/Input/` 中查看输入动作与映射。

## 资源说明

项目中包含 XL_FPSPack 与 ShotSystem 等第三方资源。使用、修改及再分发时请遵守对应资源包的许可条款与 Epic Games 内容许可协议；请勿将资源从本项目中单独提取或作为资源包再分发。

## 技术栈

- Unreal Engine 5.7
- Blueprint Visual Scripting
- Enhanced Input
- Animation Blueprint / Animation Montage
- MetaSound
- 物理材质与命中反馈
