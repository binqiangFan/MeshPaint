# MeshPaint for 3ds Max 2025

**在模型上画，在 UV 画布上修。** MeshPaint 让视口与二维画布共用一份分层贴图。可以先沿模型画出大致的色块，再放大 UV 处理边缘，最后导出贴图交给渲染材质。

*Paint directly on a 3D mesh, refine the same texture in UV space, and keep your layers editable.*

[下载 Windows 版](https://github.com/binqiangFan/MeshPaint/releases/latest) · [验证下载包](#验证下载包) · [快捷键](#常用快捷键) · [使用范围](#使用范围)

![MeshPaint 1.6 工作区，显示画笔、分层插画和颜色面板](assets/workspace.png)

## 第一次绘制

1. 在 **Releases** 下载 `MeshPaint-1.6.1-Max2025-Win64.zip`，完整解压到固定目录。GitHub 自动生成的 Source code 压缩包只含介绍、截图和发布公钥。
2. 启动 **3ds Max 2025**，将 `MeshPaint.ms` 拖入视口。请保留同级的 `maxpaint25` 文件夹，无需单独安装 Python。
3. 在测试场景里选中一个有 UV 的模型，点击 **绑定选中模型**。打开 **3D 视口直绘**，左键绘制、Ctrl 取色、右键退出。
4. 保存 `.fgpaint` 分层工程，再导出 PNG、TGA、BMP 或 PSD。绑定期间显示临时预览材质，完成后点击 **恢复材质**，把导出的贴图接到自己的渲染材质上。

需要常驻按钮时，运行 `Install-MaxPaint25Toolbar.ms`，再从 **MeshPaint** 分类添加工具栏命令。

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

## 验证下载包

本版提供独立的 RSA-3072 / SHA-256 签名。签名覆盖整个 ZIP。公钥来自 [MeshPaint 官方仓库](https://github.com/binqiangFan/MeshPaint/blob/main/MeshPaint-release.pem)，请勿使用第三方压缩包附带的公钥。

1. 在 [Releases](https://github.com/binqiangFan/MeshPaint/releases/tag/v1.6.1) 下载 ZIP 和同名的 `.zip.sig` 文件，再下载 [发布公钥](https://raw.githubusercontent.com/binqiangFan/MeshPaint/main/MeshPaint-release.pem)。将三份文件放在同一目录。
2. 在该目录中打开已安装 OpenSSL 的终端（例如 Git Bash），执行下列命令。

```sh
openssl dgst -sha256 -verify MeshPaint-release.pem -signature MeshPaint-1.6.1-Max2025-Win64.zip.sig MeshPaint-1.6.1-Max2025-Win64.zip
```

3. 确认输出为 `Verified OK` 再解压。若验证失败，请停用该副本并从官方页面重新下载。

公钥指纹（SHA-256，DER SubjectPublicKeyInfo）为 `210F335821583EF16A2E1C7AD091600687D305ED86BB5E09E7C4E5A3202156B4`。

也可用 Windows PowerShell 核对下载文件的 SHA-256，与发行页的 `.sha256` 对照。此步骤只检查文件是否一致。

```powershell
Get-FileHash .\MeshPaint-1.6.1-Max2025-Win64.zip -Algorithm SHA256
```

启动检查在本机进行。出现组件不匹配提示时，请退出 Max，将完整 ZIP 解压到新目录，并从新目录重新注册工具栏。请勿把旧版的脚本或模块复制过去。

## 使用范围

面向 Windows x64 的 3ds Max 2025，中文界面。当前工作流针对静态网格、UV 通道 1、单块纹理。已在 3ds Max 2025.3 批处理场景中验证加载、绑定、笔划同步和撤销。请先备份工程和原始贴图。修改模型几何、材质、动画时间或执行场景撤销前，请先恢复材质。更新插件前请退出 Max，再完整解压新版本。

本仓库提供二进制发布包和使用说明。MeshPaint 核心源码不公开。问题反馈请附 Max 具体版本、贴图尺寸和复现步骤，并移除私密场景信息。

© 2026 binqiangFan。未经书面许可，请勿改名发布、转售或重新打包分发。分享请使用官方仓库链接。完整说明见安装包中的 NOTICE.txt。
