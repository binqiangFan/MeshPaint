# MeshPaint for 3ds Max 2025

**[下载 MeshPaint 1.6.2 · Windows 64 位 ZIP](https://github.com/binqiangFan/MeshPaint/releases/download/v1.6.2/MeshPaint-1.6.2-Max2025-Win64.zip)**

完整解压 ZIP，打开 3ds Max 2025，把 **`MeshPaint.ms`** 拖进视口就能画。请保留旁边的 `MeshPaint_Data` 文件夹。

无需安装、注册或手动验签。若本次已运行旧版，请保存工作并重启 Max，再拖入新版。

![MeshPaint 工作区，显示画笔、分层插画和颜色面板](assets/workspace.png)

**在模型上画，在 UV 画布上修。** 视口与二维画布共用一份分层贴图。先沿模型铺色，再放大 UV 处理边缘，最后导出贴图交给渲染材质。

*Paint directly on a 3D mesh, refine the same texture in UV space, and keep your layers editable.*

## 第一次绘制

打开就能画二维贴图。要在模型上绘制，请选中带 UV 的模型，点击 **绑定选中模型**，再打开 **3D 视口直绘**。左键绘制，Ctrl 取色，右键退出。

用 Ctrl + S 保存 `.fgpaint` 分层工程，用 Ctrl + Shift + S 导出 PNG、TGA、BMP 或 PSD。绑定期间显示临时预览材质，完成后点击 **恢复材质**，把导出的贴图接到自己的渲染材质上。

<details>
<summary>可选 · 添加常驻工具栏按钮</summary>

把解压目录放在固定位置，运行 `MeshPaint_Data` 内的 `Install-MaxPaint25Toolbar.ms`，再从 **MeshPaint** 分类添加工具栏命令。升级后如需让旧按钮打开新版，请从新目录重新注册一次。

</details>

## 画布与视口

- **UV 辅助线**可单独开关，提供四档线宽和 0–100% 透明度。辅助线不会写进导出的图像。
- **分层绘制**支持图层蒙版、剪贴、调色、混合模式和自由变换。复杂剪贴和调色请保留原工程，PSD 主要用于交换像素图层。
- **Prism 投影**可以在透视或正交快照上画，再投回 UV。需要跨角度补画时，可先从正面投影开始。
- **预览同步**默认拖笔时使用 512 像素预览，停笔后恢复原尺寸。复杂场景可以改用抬笔同步。

## 常用快捷键

| 操作 | 在二维画布中 |
| --- | --- |
| 画笔、橡皮、吸管 | B、E、I |
| 调整笔径与硬度 | [ 或 ] 改笔径，Shift + [ 或 ] 改硬度 |
| 画直线 | 点起点后 Shift 点终点，或 Shift 拖动锁定横向或纵向 |
| 临时取色 | Alt + 左键 |
| 调整不透明度、流量 | 数字键、Shift + 数字键 |
| 新建图层、复制、向下合并 | Ctrl + Shift + N、Ctrl + J、Ctrl + E |
| 保存工程、另存或导出 | Ctrl + S、Ctrl + Shift + S |

## 使用范围

面向 Windows x64 的 3ds Max 2025，中文界面。当前工作流针对静态网格、UV 通道 1、单块纹理。已在 3ds Max 2025.3 批处理场景中验证加载、绑定、笔划同步和撤销。请先备份工程和原始贴图。修改模型几何、材质、动画时间或执行场景撤销前，请先恢复材质。更新插件前请退出 Max，再完整解压新版本。

本仓库提供二进制发布包和使用说明。MeshPaint 核心源码不公开。问题反馈请附 Max 具体版本、贴图尺寸和复现步骤，并移除私密场景信息。

© 2026 binqiangFan。未经书面许可，请勿改名发布、转售或重新打包分发。分享请使用官方仓库链接。完整说明见MeshPaint_Data 内的 NOTICE.txt。

[可选 · 验证下载包签名](VERIFY.md)
